# docker-unittests 内部工作机制全解

> 基于源码版本 1.1.0，Java 8，依赖 Cactoos 0.38 + docker-java 3.1.0 + SnakeYAML 1.19 + Xembly 0.22

---

## 目录

1. [架构总览：一次测试的完整生命周期](#1-架构总览一次测试的完整生命周期)
2. [CLI 参数解析体系 (`cmd/` 包)](#2-cli-参数解析体系-cmd-包)
3. [YAML 测试定义 (`yml/` 包)](#3-yaml-测试定义-yml-包)
4. [并发测试执行 (`concurrent/` 包)](#4-并发测试执行-concurrent-包)
5. [Docker 容器管理 (`process/docker/` 包)](#5-docker-容器管理-processdocker-包)
6. [测试输出格式化 (`test/` 包)](#6-测试输出格式化-test-包)
7. [扩展指南](#7-扩展指南)

---

## 1. 架构总览：一次测试的完整生命周期

入口类 `App.main()` 编排了从命令行到测试报告的完整流水线：

```
命令行参数 String[]
    │
    ▼
┌─────────────────────────────────────────────┐
│  CLI 解析                                    │
│  -f tests.yml -i maven:3.5 --threads 4      │
│    → YmlFileOf, ImageOf, ConcurrentTreads   │
│    → ContainerName (派生), YmlTags (派生)     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  YAML 解析 (SnakeYAML)                       │
│  TagsOf → YmlFile POJO                      │
│    → version, setup, tests                  │
│    → Collection<TgTest>                     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  Docker 容器生命周期                           │
│  1. Pull  — 拉取镜像 (10 min 超时)           │
│  2. Start — 创建容器 + sleep 1800 保活        │
│  3. Setup — 逐条执行 setup 命令               │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  并发测试执行 (ExecutorService)               │
│  invokeAll(Collection<TestOf>)              │
│    → 每个 TgTest 包装为 Callable<TestOutcome> │
│    → TimingOut 施加 per-thread 超时           │
│    → Future.get(timeout, unit)              │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  结果聚合 + 输出                              │
│  TestingOutcomeOf (Collection<TestOutcome>) │
│    → report(Output...)                      │
│      → StdOutput  (控制台彩色)               │
│      → XmlOutput  (Xembly XML)              │
│      → HtmlOutput (未实现, 抛异常)           │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  清理                                        │
│  Remove — stop + rm 容器 (finally 块)        │
│  Concurrent.close() — 线程池优雅关闭          │
└─────────────────────────────────────────────┘
```

设计哲学：深受 **Elegant Objects / Cactoos** 范式影响 —— 一切皆对象，大量使用装饰器(Decorator)、信封(Envelope)、惰性求值(StickyScalar)和函数式组合。没有静态工具类，没有贫血模型。

---

## 2. CLI 参数解析体系 (`cmd/` 包)

### 2.1 核心接口：`Arg<X>`

```java
// cmd/Arg.java
public interface Arg<X> {
    String name();                             // 参数标识符，如 "-f", "-i"
    X value() throws CmdArgNotFoundException;  // 解析后的值
    boolean specifiedByUser();                 // 用户是否在命令行提供了此参数
}
```

这是整个参数体系的根基。每个 CLI 参数都被建模为一个 `Arg<X>` 对象，`X` 是解析后的目标类型。内部类 `Arg.Fake<X>` 提供内存中的测试替身。

### 2.2 底层标量：`cmd/scalar/`

这两个类直接操作原始 `List<String>` 命令行 token，是参数查找的最底层：

| 类 | 接口 | 职责 |
|---|---|---|
| `ArgAt` | `Scalar<String>` | 在 args 列表中找到 flag 名称的索引，返回 `index + 1` 处的值 |
| `ArgIn` | `Scalar<Boolean>` | 判断 flag 是否存在且有效（值非空、非空白、不以 `-` 开头） |

```java
// 示例：对于 args = ["-f", "tests.yml", "-i", "maven:3.5"]
new ArgAt("-f", args).value()   // → "tests.yml"
new ArgIn("-i", args).value()   // → true
new ArgIn("--threads", args).value()  // → false
```

### 2.3 信封基类：`ArgEnvelope<X>`

包级私有（package-private），所有具体参数类都继承它。核心构造函数：

```java
ArgEnvelope(String label, List<String> args,
            Func<String, X> mapping, Scalar<Text> errorText)
```

内部逻辑：
1. 用 `StickyScalar` 包裹构造（惰性，只计算一次）
2. `value()` 先调 `ArgIn` 检查存在性 → 不存在则抛 `CmdArgNotFoundException` → 存在则用 `ArgAt` 取值 → 用 `Func` 做类型转换
3. `specifiedByUser()` 委托给 `ArgIn`

还有一个单参数构造函数 `ArgEnvelope(Scalar<Arg<X>>)`，供需要完全自定义组合的子类使用（如 `ContainerName`、`OutputOf`）。

### 2.4 具体参数实现

```
命令行: -f tests.yml -i maven:3.5 --threads 4 --timeout-per-test 30 -o xml,html
```

| 类 | Flag | 类型 `<X>` | 默认值 | 说明 |
|---|---|---|---|---|
| `YmlFileOf` | `-f` | `File` | 无（必填） | YAML 测试定义文件，`File::new` 转换 |
| `ImageOf` | `-i` | `String` | 无（必填） | Docker 镜像名称 |
| `ConcurrentTreads` | `--threads` | `Integer` | `8` | 并发线程数，`Integer::valueOf` |
| `TimeoutPerThread` | `--timeout-per-test` | `Timeout` | `5 min` | 每个测试的超时，转 `TimeoutOf(sec)` |
| `OutputOf` | `-o` | `Collection<Output>` | `[StdOutput]` | 逗号分隔：`xml`/`html`/默认 `std` |

#### 派生参数（不直接读命令行）

| 类 | 来源 | 类型 | 逻辑 |
|---|---|---|---|
| `ContainerName` | `YmlFileOf` 的 File | `Text` | 去扩展名 + `yyyyMMdd-HH-mm-ss` 时间戳 |
| `YmlTags` | `YmlFileOf` 的 File | `Tags` | 调 `TagsOf(new TextFile(file))` 解析 YAML |

### 2.5 装饰器

```java
// Alternative<X> — 提供默认值
new Alternative<>(
    new ArgOf("--threads", args),   // 原始参数
    () -> 8                          // 用户未指定时的回退值
);

// Mapped<X, Y> — 类型转换
new Mapped<>(
    Integer::valueOf,               // 转换函数
    new ArgOf("--threads", args)    // 源参数
);

// Unchecked<T> — 消除受检异常
new Unchecked<>(someArg);           // value() 抛 IllegalStateException 而非 CmdArgNotFoundException
```

### 2.6 组合示例：`ConcurrentTreads` 的内部结构

```
new ConcurrentTreads(args)
    │
    └── ArgEnvelope<Integer>(                    // 惰性构造
          └── Alternative<Integer>(              // 未指定时回退
                Mapped<Integer>(                 // String → Integer
                  Integer::valueOf,
                  ArgOf("--threads", args)       // 原始字符串查找
                ),
                () -> 8                          // 默认线程数
              ))
```

### 2.7 错误处理

- `CmdArgNotFoundException`（受检异常）—— 必填参数缺失时抛出
- `App.start()` 中捕获并映射为 `AppException`，退出码 `-3`
- 自定义错误信息，如 `"Docker image wasn't specified."` 或 `"YML file wasn't specified."`

### 2.8 Hamcrest 测试匹配器

| 匹配器 | 匹配目标 | 用途 |
|---|---|---|
| `HasValue<T>` | `Arg<T>` | 验证参数解析值等于期望值 |
| `HasValues<T>` | `Arg<Collection<T>>` | 验证集合参数包含所有期望元素 |

---

## 3. YAML 测试定义 (`yml/` 包)

### 3.1 YAML 文件格式（版本 1.1）

```yaml
version: "1.1"                          # 必填，目前只接受 "1.1"
setup:                                   # 可选，容器初始化命令列表
  - apt-get update
  - apt-get install -y curl tree
tests:                                   # 必填，测试场景列表
  - assume: "curl is installed"          #   测试场景名称（人类可读）
    cmd: "curl --version"                #   在容器内执行的命令
    output:                              #   输出断言
      startsWith: "curl 7."             #     以...开头
      endsWith: "PSL"                    #     以...结尾
      equals: "exact output"            #     完全等于
      matches: "^curl \\d+\\."          #     正则匹配
      contains:                          #     包含（可多个）
        - "Protocols: "
        - "Features"
```

### 3.2 核心接口层次

```
Tags                        ← 整个 YAML 文档
├── version(): Tag<String>  ← 格式版本
├── setup(): TgSetup        ← 容器初始化命令
│   └── value(): Iterable<String>
└── tests(): Collection<TgTest>
    └── TgTest              ← 单个测试场景
        ├── assume(): String         ← 场景名
        ├── cmd(): String            ← 要执行的命令
        └── output(): TgOutput       ← 输出断言集合
            └── value(): Collection<TgOutputPredicate>
                ├── comparingType(): String   ← "startsWith"|"endsWith"|"equals"|"matches"|"contains"
                ├── expected(): String        ← 期望值
                └── test(String actual): boolean  ← 断言判定
```

### 3.3 解析流程：`TagsOf`（SnakeYAML 集成）

```java
// yml/tag/TagsOf.java — 核心解析类
new TagsOf(new TextFile(ymlFile))
```

内部步骤：
1. 用 `org.yaml.snakeyaml.Yaml` 的 `loadAs()` 将 YAML 反序列化为私有 POJO `YmlFile`
2. `YmlFile` 有公开字段：`String version`、`Set<String> setup`、`Set<YmlTest> tests`
3. 每个 `YmlTest` 有 `String assume`、`String cmd`、`YmlTestOutput output`
4. `YmlTestOutput` 有字段 `startsWith`、`endsWith`、`equals`、`contains`（Set）、`matches`（Set）
5. 解析结果用 `StickyScalar` 缓存（YAML 只解析一次）

转换链：
```
SnakeYAML → YmlFile POJO → TagOf<String>(version)
                          → TgSetupOf(setup)
                          → Collection<TgTestOf>
                              → TgOutputOf(5 种断言 → Collection<TgOutputPredicateOf>)
```

### 3.4 断言谓词的实现

`TgOutputOf` 构造函数接收 5 种断言的字符串集合，映射为对应的 `BiFunc<String, String, Boolean>`：

| 断言类型 | Java 实现 | 语义 |
|---|---|---|
| `startsWith` | `String::startsWith` | 输出以指定前缀开头 |
| `endsWith` | `String::endsWith` | 输出以指定后缀结尾 |
| `equals` | `String::equals` | 输出完全等于指定字符串 |
| `matches` | `String::matches` | 输出匹配正则表达式 |
| `contains` | `String::contains` | 输出包含指定子串 |

`TgOutputPredicateOf` 的 `test(String actual)` 方法：
```java
// 内部实现
return new UncheckedBiFunc<>(this.predicate).apply(actual, this.expected);
```

### 3.5 信封基类 `TgEnvelope<T>`

所有 Tag 实现类的公共基类，提供统一的 null/空白校验：

```java
// yml/tag/TgEnvelope.java
public T value() throws YmlFormatException {
    T val = new UncheckedScalar<>(this.scalar).value();
    if (val == null || val.toString().isEmpty()) {
        throw new YmlFormatException("Tag '%s' is empty/missing", this.name);
    }
    return val;
}
```

### 3.6 异常体系

| 异常 | 类型 | 触发场景 |
|---|---|---|
| `YmlFormatException` | 受检（`extends IOException`） | YAML 结构错误：缺少 version、不支持的版本号、缺少必填 tag |
| `UncheckedYmlFormatException` | 非受检（`extends RuntimeException`） | `UncheckedTag`/`UncheckedTags` 装饰器转换而来 |

版本号强制校验：
```java
// TagsOf.YmlFile.tagVersion()
if (!"1.1".equals(this.version)) {
    throw new YmlFormatException("Unsupported yml version: '%s'", this.version);
}
```

### 3.7 测试替身

| 类 | 用途 |
|---|---|
| `TgTest.Fake` | 内存中的假测试定义，无需真实 YAML |
| `TgPredicateFake` | 假断言谓词，默认 `test()` 总返回 true |
| `TgPredicateIs` | Hamcrest 匹配器，验证谓词的 comparingType 和 expected |

---

## 4. 并发测试执行 (`concurrent/` 包)

### 4.1 核心编排器：`Concurrent`

```java
// concurrent/Concurrent.java — 实现 AutoCloseable
public class Concurrent implements AutoCloseable {
    private final Scalar<ExecutorService> exec;  // 线程池（惰性创建）
    private final Scalar<Timeout> thread;        // per-test 超时
    private final Timeout graceful;              // 优雅关闭超时
}
```

#### 线程池创建

```java
// 默认 8 线程，用户可通过 --threads 覆盖
Executors.newFixedThreadPool(
    threads,                          // 线程数
    new Demons("Test-%s")             // 守护线程工厂
)
```

用 `StickyScalar` 包裹，确保线程池只创建一次。

#### `execute()` 方法 — 完整生命周期

```java
public TestingOutcome execute(String image, String container, Iterable<TgTest> tags)
    throws Exception {
    try {
        // 1. 创建 DockerClient
        // 2. Pull — 拉取镜像
        // 3. Start — 创建并启动容器 (sleep 1800 保活)
        // 4. Setup — 逐条执行 setup 命令（如有）

        // 5. 并发提交所有测试
        Collection<Callable<TestOutcome>> callables = ...;  // 每个 TgTest → TestOf
        List<Future<TestOutcome>> futures =
            this.exec.value().invokeAll(callables);

        // 6. 施加超时，收集结果
        Collection<TestOutcome> results = new Mapped<>(
            new TimingOut<>(this.thread.value()),  // Future.get(timeout, unit)
            futures
        );

        // 7. 聚合
        return new TestingOutcomeOf(results);

    } catch (Exception ex) {
        throw new IllegalStateException(ex);
    } finally {
        // 8. 无论如何都清理容器
        new Remove(container, client).execute();
    }
}
```

**关键点**：`invokeAll` 会阻塞直到所有任务完成或被取消。`TimingOut` 对每个 `Future` 施加超时后，结果才惰性求值。

### 4.2 守护线程工厂：`Demons`

```java
// concurrent/Demons.java
public class Demons implements ThreadFactory {
    private final String pattern;              // "Test-%s"
    private final AtomicLong threads;          // 线程安全计数器
    private final Scalar<ThreadFactory> fct;   // 底层工厂

    public Thread newThread(Runnable task) {
        return new Named(
            new TextOf(this.pattern, this.threads.incrementAndGet()),
            new Demonized(
                () -> this.fct.value().newThread(task)
            )
        ).value();
    }
}
```

产出线程的特性：
- **守护线程**（`setDaemon(true)`）：不阻止 JVM 退出
- **命名规则**（`setName("Test-1")`）：便于日志和线程 dump 中识别
- `AtomicLong` 保证线程安全编号

标量装饰器链：
```
Scalar<ThreadFactory>.value().newThread(task)
    → Demonized: thread.setDaemon(true)
    → Named: thread.setName(String.format("Test-%s", counter))
```

### 4.3 超时控制：三层体系

```
┌──────────────────────────────────────────────────┐
│  Layer 1: Timeout 接口                            │
│  - timeout(): Long                               │
│  - measure(): TimeUnit                           │
│  实现: TimeoutOf, Timeout.No (0ms 哨兵值)          │
│                                                   │
│  Layer 2: TimeoutOf — 值对象                      │
│  new TimeoutOf(5L, TimeUnit.MINUTES)              │
│  new TimeoutOf("30")  → 30 秒                     │
│                                                   │
│  Layer 3: TimingOut<X> — 执行超时                  │
│  Func<Future<X>, X>                              │
│  apply(future) → future.get(timeout, unit)        │
└──────────────────────────────────────────────────┘
```

`TimingOut` 是超时实际执行的点：

```java
// concurrent/func/TimingOut.java
public X apply(Future<X> future) throws Exception {
    return future.get(
        this.timeout.timeout(),
        this.timeout.measure()
    );
    // 超时 → TimeoutException
    // 任务异常 → ExecutionException
    // 中断 → InterruptedException
}
```

默认超时：
- per-test：**5 分钟**（`TimeoutPerThread` 默认值）
- 镜像拉取：**10 分钟**（`Pull` 中硬编码）
- 优雅关闭：**5 秒**（`Concurrent.graceful`）

### 4.4 线程池关闭

```java
// Concurrent.close() — 两阶段关闭
public void close() {
    ExecutorService exc = this.exec.value();
    exc.shutdown();                                    // 1. 停止接受新任务
    if (!exc.awaitTermination(5, SECONDS)) {           // 2. 等待 5 秒
        exc.shutdownNow();                              // 3. 强制中断
    }
    // InterruptedException 时立即 shutdownNow() + 恢复中断标志
}
```

### 4.5 错误收集

错误处理策略是分层的：

1. **单个测试内部**：`TestOf.execute()` 捕获 Docker 输出并与断言对比，失败不抛异常，而是记录到 `TestOutcomeOf.failedConditions()`
2. **Future 层**：`TimingOut.apply()` 让 `TimeoutException`/`ExecutionException`/`InterruptedException` 向上传播
3. **编排层**：`Concurrent.execute()` 的 `catch (Exception)` 将所有异常包装为 `IllegalStateException`
4. **报告层**：`TestingOutcomeOf.report()` 在所有输出写完后再抛 `TestingFailedException`

### 4.6 测试替身

| 类 | 用途 |
|---|---|
| `ExcsrvFake` | 假 ExecutorService，内部用 `SimplifiedFuture.Fake` 同步执行 |
| `SimplifiedFuture.Fake` | `Callable.call()` 在 `Future.get()` 时同步执行，无真实并发 |
| `ExcsrvEnvelope` | ExecutorService 装饰器基类，只实现 `submit` 和 `invokeAll` |

---

## 5. Docker 容器管理 (`process/docker/` 包)

### 5.1 类层次

```
DockerProcess (接口)
    │
    └── DockerProcessEnvelope (装饰器基类)
        ├── Pull        — docker pull
        ├── Start       — docker create + start
        ├── ExecTty     — docker exec
        ├── Remove      — docker stop + rm
        ├── UnixProcess — OS 原生进程
        └── Timed       — 计时装饰器（包裹任意 DockerProcess）
```

所有命令类都继承 `DockerProcessEnvelope`，构造时传入 `DockerClient` 和操作参数，向 `super()` 提供一个 `Scalar<DockerProcess>` 惰性工厂。

### 5.2 DockerClient 工厂

```java
// process/docker/Docker.java
public class Docker implements Scalar<DockerClient> {
    public DockerClient value() {
        return DockerClientBuilder.getInstance().build();
    }
}
```

每次调用构建一个默认客户端（无连接池、无复用）。

### 5.3 镜像拉取：`Pull`

```java
// process/docker/cmd/Pull.java
client.pullImageCmd(img)
    .exec(new PullCallback(out))
    .awaitCompletion(10, TimeUnit.MINUTES);
```

- `PullCallback` 继承 `PullImageResultCallback`，在 `onNext()` 中收集拉取响应到 `Collection<String>`
- `onError()` 将异常栈也追加到同一集合
- 10 分钟硬编码超时（代码中有 `@todo` 标记需要可配置化）
- 拉取失败抛 `DockerImageNotFoundException`，提供三种可能原因的诊断信息

### 5.4 容器创建与启动：`Start`

```java
// process/docker/cmd/Start.java
String containerId = client.createContainerCmd(img)
    .withCmd("sleep", "1800")    // 30 分钟保活命令
    .withName(name)
    .exec().getId();
client.startContainerCmd(containerId).exec();
```

- 使用 `sleep 1800` 作为保活，因为某些镜像没有 entrypoint
- 30 分钟硬编码（代码中有 `@todo` 标记）
- 返回容器 ID 作为 `TextCmdOutput`

### 5.5 命令执行：`ExecTty`

```java
// process/docker/cmd/ExecTty.java
String[] cmdArray = new Splitted(cmd, " ").toStringArray();

String execId = client.execCreateCmd(containerName)
    .withCmd(cmdArray)
    .withAttachStdout(true)
    .withAttachStderr(true)
    .exec().getId();

ByteArrayOutputStream logs = new ByteArrayOutputStream();
client.execStartCmd(execId)
    .withDetach(false)
    .withTty(tty)
    .exec(new ExecStartResultCallback(logs, logs))
    .awaitCompletion();    // 无超时！潜在挂起风险
```

- 命令字符串按空格拆分
- stdout 和 stderr 都写入同一个 `ByteArrayOutputStream`
- `awaitCompletion()` 无超时限制（潜在风险点）
- TTY 模式可配置，默认 `false`

### 5.6 容器清理：`Remove`

```java
// process/docker/cmd/Remove.java
client.stopContainerCmd(container).exec();     // 先停止
client.removeContainerCmd(container).exec();   // 再删除
```

- 按容器名称（非 ID）操作
- 无 `force` 选项，如 stop 失败则 rm 也会失败
- 无 try/catch，异常直接传播
- 在 `Concurrent.execute()` 的 `finally` 块中调用，保证执行

### 5.7 计时装饰器：`Timed`

```java
// process/docker/Timed.java
public CmdOutput execute() throws DockerProcessExecutionException {
    Instant start = Instant.now();                              // 记录开始时间
    CmdOutput output = this.origin.value().execute();           // 委托执行
    return new TimedCmdOutput(start, output);                   // 包装耗时
}
```

利用 JLS 1.8 §15.7.4（参数从左到右求值）保证时间戳在执行前捕获。

### 5.8 输出类型

| 类 | 来源 | 内容 |
|---|---|---|
| `TextCmdOutput` | Pull/Start/ExecTty/Remove | 纯字符串输出 |
| `TimedCmdOutput` | Timed 装饰器 | 字符串 + 耗时 "Elapsed: 2.3s" |
| `CmdOutputOf` | UnixProcess | 从 OS Process 的 InputStream 收集 |

### 5.9 容器生命周期时序图

```
时间轴 →

Pull ──────────→ Start ──→ Setup[] ──→ ExecTty ──→ ExecTty ──→ ... ──→ Remove
(10min max)     (sleep 1800)            (test 1)   (test 2)            (stop+rm)
                                                        │
                                                        │ 并发
                                                        ▼
                                              ┌─────────────────┐
                                              │ Test-1: ExecTty │
                                              │ Test-2: ExecTty │
                                              │ Test-N: ExecTty │
                                              └─────────────────┘
```

所有并发测试共享同一个运行中的容器实例。

---

## 6. 测试输出格式化 (`test/` 包)

### 6.1 接口层次

```
Output (接口)
├── void print(TestingOutcome outcome)
│
├── StdOutput (标准控制台输出)
├── XmlOutput (XML 报告文件)
└── HtmlOutput (未实现的存根)
```

### 6.2 测试结果模型

```
TestingOutcome (extends Iterable<TestOutcome>)
├── successful(): boolean        — 所有测试是否通过
├── report(Output... outputs)    — 写入一个或多个输出格式
│
└── TestOutcome (单个测试结果)
    ├── successful(): boolean
    ├── scenario(): String              — 测试场景名
    ├── cmd(): String                   — 执行的 Docker 命令
    ├── rawOutput(): String             — Docker 原始输出
    ├── expectedConditions(): Collection<TgOutputPredicate>
    └── failedConditions(): Collection<TgOutputPredicate>
```

`TestingOutcomeOf` 的成功判定：
```java
new And(TestOutcome::successful, tests).value()  // 所有测试通过才为 true
```

`report()` 方法的行为：
1. 遍历所有 `Output` 实例，调用 `output.print(this)`
2. 如果 `!successful()`，抛出 `TestingFailedException`

### 6.3 StdOutput — 控制台彩色输出

```java
// test/output/std/StdOutput.java
public void print(TestingOutcome outcome) {
    for (TestOutcome test : outcome) {
        this.print(test);              // 逐条打印
    }
    // 最终汇总
    if (outcome.successful()) {
        this.print("Testing successful.");    // 绿色
    } else {
        this.print("Testing failed.");        // 红色
    }
}
```

单条测试的打印委托给 `MsgPassed` 或 `MsgFailed`：

#### MsgPassed — 成功消息

```
> curl is installed PASSED
```

单行输出，`PASSED` 用绿色（`GreenText`）。

#### MsgFailed — 失败消息（详细多行）

```
> curl version check FAILED
  command: "curl --version"
  output:  "curl 7.58.0 (x86_64-pc-linux-gnu) libcurl/7.58.0 ...
            Protocols: dict file ftp ftps gopher http https ...
            Features: AsynchDNS IDN IPv6 Largefile ..."
  expected output:
    startsWith: "curl 8."
    contains: "HTTP/2"
  mismatch:
    startsWith: "curl 8."
```

结构（7 个段落拼接）：
1. 场景名 + `FAILED`（红色）
2. 执行的命令
3. Docker 原始输出（每行最多 90 字符，正则 `(?<=\G.{90})` 分割）
4. `expected output:` 标题
5. 所有期望的断言（缩进 4 空格）
6. `mismatch:` 标题
7. 失败的断言（缩进 4 空格）

### 6.4 XmlOutput — XML 报告

```java
// test/output/XmlOutput.java — 使用 Xembly 库构建 XML
public void print(TestingOutcome outcome) {
    Directives report = new Directives()
        .add("report").attr("format-version", version)
        .add("image").set(imageName).up()
        .add("tests").attr("overall-status", decode(outcome.successful()));

    for (TestOutcome test : outcome) {
        report.add("test")
            .add("scenario").set(test.scenario()).up()
            .add("status").set(decode(test.successful())).up()
            .add("expectedThatOutput");
        for (TgOutputPredicate pred : test.expectedConditions()) {
            report.add(pred.comparingType()).set(pred.expected()).up();
        }
        report.up()  // close expectedThatOutput
            .add("docker")
                .add("command").set(test.cmd()).up()
                .add("output").set(test.rawOutput()).up()
                .add("failed");
        for (TgOutputPredicate pred : test.failedConditions()) {
            report.add(pred.comparingType()).set(pred.expected()).up();
        }
        report.up().up().up();  // close failed, docker, test
    }

    // 写入文件
    String xml = new Xembler(report).xmlQuietly();
    // 通过 TeeInput 写入 FileWriter
}
```

生成的 XML 结构：
```xml
<report format-version="1.1">
  <image>maven:3.5</image>
  <tests overall-status="failed">
    <test>
      <scenario>curl is installed</scenario>
      <status>passed</status>
      <expectedThatOutput>
        <startsWith>curl 7.</startsWith>
        <contains>Protocols: </contains>
      </expectedThatOutput>
      <docker>
        <command>curl --version</command>
        <output>curl 7.58.0 ...</output>
        <failed/>
      </docker>
    </test>
  </tests>
</report>
```

配置通过 `Property` 对象从 properties 文件读取：
- `output.xml.version` — 格式版本号
- `output.xml.file` — 输出文件路径

**已知问题**（代码中 `@todo` 标记）：`<failed>` 标签即使测试通过也会输出（空标签），应当只在有失败断言时才输出。

### 6.5 HtmlOutput — 未实现存根

```java
// test/output/HtmlOutput.java
public void print(TestingOutcome outcome) {
    throw new UnsupportedOperationException("#print()");
    // @todo #24:4h — HTML 输出待实现
}
```

实现了 `equals()`/`hashCode()`，基于类型判断（`instanceof HtmlOutput`）。

### 6.6 StdOutput 与 XmlOutput 对比

| 特性 | StdOutput | XmlOutput |
|---|---|---|
| 输出目标 | `System.out`（或自定义 PrintStream） | 文件（路径从 properties 读取） |
| 格式 | 彩色纯文本，人类可读 | 结构化 XML，机器可读 |
| 依赖库 | JAnsi（ANSI 转义序列） | Xembly + jcabi-xml |
| 失败详情 | 7 段式详细报告，90 字符折行 | 嵌套 XML 标签 |
| 汇总信息 | "Testing successful." / "Testing failed." | `overall-status` 属性 |
| 实现状态 | 完整 | 完整（有 `@todo` 优化项） |

---

## 7. 扩展指南

### 7.1 编写 YAML 测试用例

```yaml
version: "1.1"
setup:
  - apt-get update
  - apt-get install -y python3
tests:
  - assume: "Python3 is available"
    cmd: "python3 --version"
    output:
      startsWith: "Python 3"

  - assume: "pip can be installed"
    cmd: "apt-get install -y python3-pip && pip3 --version"
    output:
      contains:
        - "pip"
        - "python"

  - assume: "regex match on date"
    cmd: "date"
    output:
      matches: "\\d{4}"
```

运行命令：
```bash
java -jar docker-unittests.jar \
  -f my-tests.yml \
  -i ubuntu:20.04 \
  --threads 4 \
  --timeout-per-test 60 \
  -o xml
```

### 7.2 理解并发执行的线程模型

```
主线程 (main)
    │
    ├── Concurrent.execute()
    │   ├── Pull（同步，阻塞）
    │   ├── Start（同步，阻塞）
    │   ├── Setup[]（同步，逐条执行）
    │   │
    │   ├── ExecutorService.invokeAll()     ← 阻塞直到所有任务完成
    │   │   ├── Test-1 (daemon) → ExecTty → TestOf.call() → TestOutcome
    │   │   ├── Test-2 (daemon) → ExecTty → TestOf.call() → TestOutcome
    │   │   ├── Test-3 (daemon) → ExecTty → TestOf.call() → TestOutcome
    │   │   └── ...
    │   │
    │   ├── TimingOut 逐个应用超时           ← Future.get(timeout, unit)
    │   │
    │   └── finally: Remove（同步，阻塞）
    │
    └── Concurrent.close()
        ├── shutdown()
        ├── awaitTermination(5s)
        └── shutdownNow() (if needed)
```

**关键认知**：
- 所有测试共享同一个容器实例
- 测试之间没有隔离（同一容器的 exec），需注意副作用
- 守护线程不会阻止 JVM 退出
- `invokeAll` 是阻塞调用，主线程会等待所有任务完成
- 超时在 `Future.get()` 上施加，不是在 Docker exec 上

### 7.3 扩展新的输出格式

实现 `Output` 接口：

```java
public class JsonOutput implements Output {

    private final Path outputFile;

    public JsonOutput(Path outputFile) {
        this.outputFile = outputFile;
    }

    @Override
    public void print(TestingOutcome outcome) {
        // 1. 遍历 TestingOutcome（它是 Iterable<TestOutcome>）
        // 2. 访问每个 TestOutcome 的:
        //    - scenario(), cmd(), rawOutput()
        //    - successful(), expectedConditions(), failedConditions()
        // 3. 序列化为目标格式
        // 4. 写入文件

        // 示例伪代码:
        JsonObject root = new JsonObject();
        root.addProperty("overallStatus",
            outcome.successful() ? "passed" : "failed");

        JsonArray tests = new JsonArray();
        for (TestOutcome test : outcome) {
            JsonObject t = new JsonObject();
            t.addProperty("scenario", test.scenario());
            t.addProperty("status",
                test.successful() ? "passed" : "failed");
            t.addProperty("command", test.cmd());
            t.addProperty("output", test.rawOutput());

            JsonArray failed = new JsonArray();
            for (TgOutputPredicate pred : test.failedConditions()) {
                JsonObject f = new JsonObject();
                f.addProperty("type", pred.comparingType());
                f.addProperty("expected", pred.expected());
                failed.add(f);
            }
            t.add("failed", failed);
            tests.add(t);
        }
        root.add("tests", tests);

        Files.writeString(this.outputFile, root.toString());
    }
}
```

然后在 `OutputOf` 中注册新格式：

```java
// 在 OutputOf 的 MapOf 中添加:
"json" → () -> new JsonOutput(Paths.get("report.json"))
```

或者通过 `Alternative` 装饰器在命令行中支持：
```bash
java -jar docker-unittests.jar -f tests.yml -i ubuntu:20.04 -o json
```

---

## 附录 A：关键设计模式速查

| 模式 | 使用位置 | 说明 |
|---|---|---|
| **装饰器 (Decorator)** | `Alternative`, `Mapped`, `Unchecked`, `Timed` | 不修改原对象，叠加新行为 |
| **信封 (Envelope)** | `ArgEnvelope`, `DockerProcessEnvelope`, `TgEnvelope`, `ExcsrvEnvelope` | 基类封装通用逻辑，子类只需提供构造参数 |
| **惰性求值 (Lazy)** | `StickyScalar`, `UncheckedScalar` | 延迟初始化，结果缓存 |
| **函数式组合** | `Func<>`, `BiFunc<>`, `Scalar<>` | 用 Cactoos 的函数式接口替代传统工具类 |
| **测试替身 (Fake)** | `Arg.Fake`, `TgTest.Fake`, `TgPredicateFake`, `ExcsrvFake`, `SimplifiedFuture.Fake` | 内存中模拟，无需真实 Docker/YAML |

## 附录 B：CLI 参数速查表

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `-f <file>` | 是 | — | YAML 测试定义文件路径 |
| `-i <image>` | 是 | — | Docker 镜像名称（如 `maven:3.5`） |
| `--threads <n>` | 否 | `8` | 并发测试线程数 |
| `--timeout-per-test <sec>` | 否 | `300`（5分钟） | 每个测试的超时秒数 |
| `-o <formats>` | 否 | `std` | 输出格式，逗号分隔：`xml`, `html` |

## 附录 C：退出码

| 退出码 | 含义 |
|---|---|
| `0` | 所有测试通过 |
| `-1` | 测试执行失败（`TestingFailedException`） |
| `-2` | YAML 格式错误（`YmlFormatException`） |
| `-3` | CLI 参数缺失（`CmdArgNotFoundException`） |
| `-4` | 其他运行时异常 |
