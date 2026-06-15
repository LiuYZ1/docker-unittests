# docker-unittests 内部工作机制

> 基于 v1.1.0 源码分析。目标读者：Java 开发者。

## 目录

1. [全局架构](#1-全局架构)
2. [CLI 参数解析体系 (`cmd/`)](#2-cli-参数解析体系)
3. [YAML 测试定义 (`yml/`)](#3-yaml-测试定义)
4. [并发测试执行 (`concurrent/`)](#4-并发测试执行)
5. [Docker 容器管理 (`process/`)](#5-docker-容器管理)
6. [测试输出格式化 (`test/output/`)](#6-测试输出格式化)
7. [端到端执行流程](#7-端到端执行流程)
8. [扩展指南](#8-扩展指南)

---

## 1. 全局架构

docker-unittests 是一个用 Docker 容器做单元测试的 Java CLI 工具。用户在 YAML 文件中描述测试场景（Docker 镜像 + 命令 + 断言），工具拉取镜像、启动容器、并发执行命令、比对输出、生成报告。

### 核心依赖

| 库 | 用途 |
|---|---|
| **Cactoos** (org.cactoos) | Elegant Objects 风格的函数式基础库，提供 `Scalar`、`Func`、`Text`、`StickyScalar` 等 |
| **docker-java** | Docker Engine API 的 Java 客户端，用于镜像拉取、容器生命周期管理 |
| **SnakeYAML** | YAML 文件解析 |
| **Xembly** | XML 文档构建（用于 JUnit 格式报告） |
| **Hamcrest** | 测试断言匹配器（项目自身的单元测试中大量使用） |

### 设计哲学

整个代码库严格遵循 **Elegant Objects** 编程范式：

- **Envelope 模式**：抽象基类持有 `Scalar<T>` 延迟委托，具体子类只需提供构造逻辑。如 `ArgEnvelope`、`TgEnvelope`、`DockerProcessEnvelope`、`CmdOutputEnvelope`。
- **Decorator 模式**：`Alternative`、`Mapped`、`Unchecked`、`Timed` 等类通过组合而非继承添加行为。
- **不可变对象**：所有类要么 `final`、要么 package-private，字段全部 `final`，无 setter。
- **函数式组合**：通过 Cactoos 的 `Scalar`、`Func`、`StickyScalar`（惰性求值 + 缓存）实现声明式管道。

### 包结构总览

```
com.github.dgroup.dockertest
├── App.java                    # 主入口
├── cmd/                        # CLI 参数解析
│   ├── Arg<X>                  # 核心接口：一个类型化的命令行参数
│   ├── arg/                    # 具体参数实现 + 装饰器
│   └── scalar/                 # 底层参数查找 (ArgAt, ArgIn)
├── yml/                        # YAML 解析 & 测试定义模型
│   └── tag/                    # Tag 接口的具体实现
│       ├── output/             # 输出断言谓词
│       ├── test/               # 单个测试定义
│       └── setup/              # 容器初始化指令
├── concurrent/                 # 并发执行引擎
│   ├── scalar/                 # 线程工厂装饰器 (Named, Demonized)
│   └── func/                   # Future 超时提取 (TimingOut)
├── process/                    # 进程 & 命令输出抽象
│   ├── docker/                 # Docker API 客户端
│   │   └── cmd/                # 具体 Docker 命令 (Pull, Start, ExecTty, Remove)
│   └── output/                 # 命令输出捕获 (TextCmdOutput, TimedCmdOutput)
├── test/                       # 测试执行 & 结果模型
│   ├── outcome/                # TestOutcome / TestingOutcome 实现
│   └── output/                 # 报告格式 (Std, XML, HTML)
│       └── std/                # 控制台输出 (彩色文本)
├── text/                       # 文本工具 (着色、截断、拼接)
├── termination/                # JVM 退出码控制
└── scalar/                     # 条件标量 (If, StrictIf)
```

---

## 2. CLI 参数解析体系

> 源码位置：`cmd/Arg.java`、`cmd/arg/`、`cmd/scalar/`

### 2.1 核心接口 `Arg<X>`

```java
public interface Arg<X> {
    String name();                              // 参数标志，如 "-f"、"-i"
    X value() throws CmdArgNotFoundException;   // 类型化的值
    boolean specifiedByUser();                  // 用户是否在命令行指定了该参数
}
```

泛型 `X` 使同一接口可以表达 `Arg<String>`、`Arg<File>`、`Arg<Integer>`、`Arg<Timeout>`、`Arg<Tags>`、`Arg<Collection<Output>>` 等不同类型。

### 2.2 底层查找：`scalar/` 子包

在 `ArgEnvelope` 内部，两个 `Scalar` 实现负责从原始 `List<String>` 中定位参数：

| 类 | 职责 | 逻辑 |
|---|---|---|
| `ArgIn` | 判断参数是否存在 | `args.indexOf(flag) >= 0`，且下一个元素非空、不以 `-` 开头 |
| `ArgAt` | 提取参数值 | `args.get(args.indexOf(flag) + 1)` |

```
命令行：java -jar app.jar -f tests.yml -i openjdk:9 --threads 4
                           ^            ^             ^
                        ArgIn/ArgAt  ArgIn/ArgAt   ArgIn/ArgAt
```

### 2.3 基类 `ArgEnvelope<X>`

`ArgEnvelope` 是 package-private 的 Envelope 基类，所有具体参数类都继承它。它持有一个 `Scalar<Arg<X>> origin`（通过 `StickyScalar` 惰性求值并缓存），并将 `name()`、`value()`、`specifiedByUser()` 三个方法全部委托给内部的匿名 `Arg<X>`。

主构造器的核心逻辑：

```java
ArgEnvelope(String label, List<String> args, Func<String, X> fnc) {
    // 内部构造匿名 Arg<X>：
    //   specifiedByUser() → new ArgIn(label, args).value()
    //   value()           → if (!specifiedByUser()) throw ...;
    //                       else fnc.apply(new ArgAt(label, args).value())
}
```

辅助构造器 `ArgEnvelope(Scalar<Arg<X>>)` 接受预组装好的装饰器链，供 `ConcurrentTreads`、`TimeoutPerThread`、`OutputOf` 等使用。

### 2.4 装饰器三件套

| 装饰器 | 作用 | 典型用法 |
|---|---|---|
| **`Mapped<X,Y>`** | 类型转换：对 `Arg<X>` 的值应用 `Func<X,Y>` 得到 `Arg<Y>` | `String → Integer`、`String → Timeout` |
| **`Alternative<X>`** | 默认值：原参数未指定时返回备选值 | `--threads` 默认 8、`--timeout-per-test` 默认 5 分钟 |
| **`Unchecked<T>`** | 异常转换：将 checked `CmdArgNotFoundException` 转为 unchecked `IllegalStateException` | Hamcrest 匹配器、lambda 中使用 |

三者可自由组合。典型的三层叠加模式：

```
ArgOf (原始 String)
  └─ Mapped (String → 目标类型)
       └─ Alternative (提供默认值)
```

### 2.5 具体参数类型一览

| 类 | CLI 标志 | 值类型 `X` | 转换逻辑 |
|---|---|---|---|
| `ArgOf` | 任意 | `String` | 恒等函数，无转换 |
| `ImageOf` | `-i` | `String` | 委托 `ArgOf("-i", args)`，自定义错误信息 |
| `YmlFileOf` | `-f` | `File` | `String → new File(s)`，通过 `StickyFunc` 缓存 |
| `ConcurrentTreads` | `--threads` | `Integer` | `ArgOf → Mapped(Integer::valueOf) → Alternative(8)` |
| `TimeoutPerThread` | `--timeout-per-test` | `Timeout` | `ArgOf → Mapped(s → new TimeoutOf(s, SECONDS)) → Alternative(5 MIN)` |
| `OutputOf` | `-o` | `Collection<Output>` | 逗号分割 → 映射到 `XmlOutput`/`HtmlOutput`，默认 `StdOutput` |
| `ContainerName` | (合成) | `Text` | 从 `Arg<File>` 提取文件名 + 时间戳 `yyyyMMdd-HH-mm-ss` |
| `YmlTags` | (依赖 `-f`) | `Tags` | 从 `Arg<File>` 读取文件内容 → `TagsOf(TextFile(...))` 解析 |

### 2.6 参数间的依赖关系

```
原始 List<String> args
    │
    ├─ YmlFileOf ──────────→ Arg<File>
    │      │
    │      ├─ ContainerName → Arg<Text>   (文件名 + 时间戳)
    │      └─ YmlTags ─────→ Arg<Tags>   (解析 YAML 内容)
    │
    ├─ ImageOf ────────────→ Arg<String>
    ├─ ConcurrentTreads ───→ Arg<Integer>
    ├─ TimeoutPerThread ───→ Arg<Timeout>
    └─ OutputOf ───────────→ Arg<Collection<Output>>
```

`ContainerName` 和 `YmlTags` 的构造器接收 `Arg<File>`（即 `YmlFileOf` 的实例），形成了参数间的函数式组合链。

---

## 3. YAML 测试定义

> 源码位置：`yml/`、`yml/tag/`、`yml/tag/output/`、`yml/tag/test/`、`yml/tag/setup/`

### 3.1 YAML 文件格式

```yaml
version: 1.1                          # 必须为 "1.1"

setup:                                 # 可选：容器启动后、测试前执行的 shell 命令
  - apt-get update
  - apt-get install -y tree

tests:                                 # 必须：测试场景列表
  - assume: java version is 1.9        # 场景描述（人类可读）
    cmd:    java -version               # 在容器内执行的命令
    output:                             # 断言条件（至少一种，可组合）
      contains:                         # 输出必须包含这些子串
        - openjdk version "9.0.1"
        - build 9.0.1+11-Debian

  - assume: curl version is 7.xxx
    cmd:    curl --version
    output:
      startsWith: curl 7.              # 输出必须以此开头
      matches:                          # 输出必须匹配这些正则
        - "^curl\\s7.*"
      contains:
        - AsynchDNS IDN IPv6

  - assume: tree is installed
    cmd:    tree --version
    output:
      contains: ["Steve Baker", "Florian Sesser"]
```

### 3.2 五种断言谓词

| YAML 键 | 值类型 | Java 方法引用 | 语义 |
|---|---|---|---|
| `contains` | String 或 String 列表 | `String::contains` | 实际输出包含该子串 |
| `equals` | String | `String::equals` | 实际输出完全等于该字符串 |
| `startsWith` | String | `String::startsWith` | 实际输出以此为前缀 |
| `endsWith` | String | `String::endsWith` | 实际输出以此为后缀 |
| `matches` | String 或 String 列表 | `String::matches` | 实际输出匹配该正则表达式 |

同一个 `output:` 块中可以组合多种谓词，**所有谓词必须全部通过**测试才算成功。`contains` 和 `matches` 支持列表（多个值），其余为单值。

### 3.3 接口层次与 YAML 结构的映射

```
Tags (整个 YAML 文件)
 ├── Tag<String> version        →  "1.1"
 ├── TgSetup extends Tag<Iterable<String>>  →  setup 命令列表
 └── Collection<TgTest>         →  tests 列表
      └── TgTest (单个测试)
           ├── assume() → String (场景名)
           ├── cmd()    → String (Docker 命令)
           └── output() → TgOutput extends Tag<Collection<TgOutputPredicate>>
                            └── TgOutputPredicate (单个断言)
                                 ├── comparingType() → "contains" | "equals" | ...
                                 ├── expected()      → 期望值字符串
                                 └── test(actual)    → boolean
```

### 3.4 解析流程：从 YAML 文本到类型化对象

解析入口是 `TagsOf`，它是 `Tags` 接口的唯一实现：

```
YAML 文本
    │  SnakeYAML (Constructor + loadAs)
    ▼
TagsOf.YmlFile (POJO)
    ├── String version
    ├── Set<String> setup
    └── Set<YmlTest> tests
         ├── String assume
         ├── String cmd
         └── YmlTestOutput output
              ├── String startsWith
              ├── String endsWith
              ├── String equals
              ├── Set<String> contains
              └── Set<String> matches
    │
    │  tagVersion() / tagSetup() / tagTests()
    ▼
Tags 接口实例
    ├── TagOf<String>("1.1", "version")    ← 并校验必须 == "1.1"
    ├── TgSetupOf(SafeSet(setup))
    └── List<TgTestOf>
         └── TgTestOf(
               TagOf(assume), TagOf(cmd),
               TgOutputOf(starts, ends, eql, matches, contains)
             )
              └── TgOutputOf 将每个 Set<String> 映射为 TgOutputPredicateOf
                  例: "contains" + "openjdk" → TgOutputPredicateOf("contains", "openjdk", String::contains)
```

**关键实现细节：**

- `TagsOf` 的构造器使用 `new Yaml(new Constructor(YmlFile.class)).loadAs(...)` 将 YAML 反序列化为 `YmlFile` POJO（公有字段，SnakeYAML 通过反射填充）。
- 结果包装在 `StickyScalar` 中，确保只解析一次。
- `TgEnvelope<T>` 是所有 `Tag` 实现的基类，提供空值/null 检查——如果标签缺失或为空，`value()` 抛出 `YmlFormatException`。
- `SafeSet` 将可能为 null 的 `Set` 安全地转换为空集合。

### 3.5 Unchecked 包装器模式

由于 `Tag.value()` 声明抛出 `YmlFormatException`（extends `IOException`），在 lambda 和 Hamcrest 匹配器中无法直接使用。因此提供了三个 Unchecked 装饰器：

| 装饰器 | 包装对象 | 转换 |
|---|---|---|
| `UncheckedTag<T>` | `Tag<T>` | `YmlFormatException → UncheckedYmlFormatException` |
| `UncheckedTags` | `Tags` | 同上 |
| `UncheckedTgTest` | `TgTest` | `YmlFormatException → UncheckedIOException` |

---

## 4. 并发测试执行

> 源码位置：`concurrent/`、`concurrent/scalar/`、`concurrent/func/`

### 4.1 `Concurrent`——核心编排器

`Concurrent` 实现 `AutoCloseable`，是测试执行的中枢。它持有三个状态：

```java
public final class Concurrent implements AutoCloseable {
    private final UncheckedScalar<ExecutorService> exec;  // 线程池（惰性创建）
    private final Scalar<Timeout> thread;                  // 每个测试的超时
    private final Scalar<Timeout> graceful;                // 线程池关闭超时
}
```

### 4.2 `execute()` 方法——完整执行序列

```java
public TestingOutcome execute(String image, Text container, Tags tags) {
    try (DockerClient client = new Docker().value()) {
        try {
            // 1. 拉取镜像
            new Pull(image, client).execute();
            // 2. 启动容器（sleep 1800 保活 30 分钟）
            new Start(image, container, client).execute();
            // 3. 执行 setup 指令（逐条串行）
            for (String instruction : tags.setup().value()) {
                new ExecTty(instruction, container, client, true).execute();
            }
            // 4. 并发执行所有测试
            return new TestingOutcomeOf(
                new ArrayList<>(
                    new Mapped<>(
                        new TimingOut<>(this.thread),    // 对每个 Future 施加超时
                        this.exec.value().invokeAll(     // 提交所有 Callable
                            new Mapped<>(
                                tgTest -> new TestOf(    // 每个 YAML 测试 → Callable
                                    tgTest,
                                    new ExecTty(tgTest.cmd(), container, client)
                                ),
                                tags.tests()
                            )
                        )
                    )
                )
            );
        } finally {
            // 5. 清理容器
            new Remove(container, client).execute();
        }
    }
}
```

### 4.3 线程模型

```
┌─────────────────────────────────────────────────────────┐
│                    Concurrent.execute()                   │
│                                                           │
│  ExecutorService = Executors.newFixedThreadPool(N, ...)   │
│  N = --threads 参数值 (默认 8)                             │
│  ThreadFactory = Demons("Test-%s")                        │
│                                                           │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐     ┌─────────┐    │
│  │ Test-1  │ │ Test-2  │ │ Test-3  │ ... │ Test-N  │    │
│  │ daemon  │ │ daemon  │ │ daemon  │     │ daemon  │    │
│  │ TestOf  │ │ TestOf  │ │ TestOf  │     │ TestOf  │    │
│  └────┬────┘ └────┬────┘ └────┬────┘     └────┬────┘    │
│       │           │           │                │          │
│       ▼           ▼           ▼                ▼          │
│    Future      Future      Future           Future        │
│       │           │           │                │          │
│       └───────────┴─────┬─────┴────────────────┘          │
│                         │                                 │
│                   TimingOut.apply()                        │
│              future.get(timeout, unit)                     │
│          (默认 10 分钟 / 可通过 CLI 配置)                    │
│                         │                                 │
│                         ▼                                 │
│               TestingOutcomeOf(results)                    │
└─────────────────────────────────────────────────────────┘
```

**线程创建链（`Demons.newThread()`）：**

```java
// 1. 从 JDK 默认工厂创建线程
Thread t = Executors.defaultThreadFactory().newThread(task);
// 2. Demonized 装饰器：设为守护线程
t.setDaemon(true);
// 3. Named 装饰器：设置线程名 "Test-1", "Test-2", ...
t.setName(String.format("Test-%s", counter.incrementAndGet()));
```

守护线程确保测试完成后 JVM 可以正常退出，不会被工作线程阻塞。

### 4.4 超时控制

| 超时点 | 默认值 | 来源 | 作用 |
|---|---|---|---|
| 单测试超时 | 10 分钟 | `--timeout-per-test` CLI 参数，经 `TimeoutPerThread` 解析 | `TimingOut` 调用 `future.get(timeout, unit)` |
| 线程池关闭超时 | 5 秒 | 硬编码 | `Concurrent.close()` 中 `awaitTermination` |
| 镜像拉取超时 | 10 分钟 | `Pull` 硬编码 | `PullCallback.awaitCompletion(10, MINUTES)` |

**`TimingOut<X>` 的工作原理：**

它实现 `Func<Future<X>, X>`，在 `apply()` 中调用 `future.get(timeout, unit)`。如果测试在超时内未完成，`Future.get()` 抛出 `TimeoutException`。

### 4.5 线程池关闭（`Concurrent.close()`）

```java
public void close() {
    exec.shutdown();                              // 停止接受新任务
    if (!exec.awaitTermination(5, SECONDS)) {     // 等待 5 秒
        exec.shutdownNow();                       // 超时则强制关闭
    }
    // 处理 InterruptedException：重新中断 + 强制关闭
}
```

由于 `Concurrent` 实现 `AutoCloseable`，在 `App.start()` 中通过 try-with-resources 自动关闭。

---

## 5. Docker 容器管理

> 源码位置：`process/`、`process/docker/`、`process/docker/cmd/`、`process/output/`

### 5.1 接口层次

```
DockerProcess (接口)
    │ execute() → CmdOutput
    │
    └── DockerProcessEnvelope (抽象基类，final execute())
         ├── Pull       ─ docker-java API: pullImageCmd
         ├── Start      ─ docker-java API: createContainerCmd + startContainerCmd
         ├── ExecTty    ─ docker-java API: execCreateCmd + execStartCmd
         ├── Remove     ─ docker-java API: stopContainerCmd + removeContainerCmd
         ├── Timed      ─ 装饰器：记录执行耗时
         └── UnixProcess ─ 备选路径：通过 ProcessBuilder 执行 shell 命令
```

**重要：所有 `cmd/` 类使用 docker-java 的编程 API（通过 `DockerClient`），而非拼接 `docker` shell 命令。**

### 5.2 容器生命周期

```
  ┌──────────────┐
  │  Pull(image)  │  client.pullImageCmd(img).exec(callback).awaitCompletion(10min)
  │  拉取镜像      │  通过 PullCallback 收集进度输出
  └──────┬───────┘
         ▼
  ┌──────────────────────┐
  │  Start(image, name)   │  client.createContainerCmd(img)
  │  创建 & 启动容器       │      .withCmd("sleep", "1800")  ← 保活 30 分钟
  │                        │      .withName(containerName)
  │                        │  client.startContainerCmd(id).exec()
  └──────┬───────────────┘
         ▼
  ┌──────────────────────┐
  │  ExecTty (setup 指令)  │  for each setup command:
  │  串行执行初始化         │    client.execCreateCmd(name).withCmd(tokens).exec()
  └──────┬───────────────┘    client.execStartCmd(execId).exec(callback)
         ▼
  ┌──────────────────────┐
  │  ExecTty (测试命令)    │  并发执行，每个 TestOf 持有一个 ExecTty
  │  并发执行测试          │  stdout + stderr → ByteArrayOutputStream → TextCmdOutput
  └──────┬───────────────┘
         ▼
  ┌──────────────────────┐
  │  Remove(name)         │  client.stopContainerCmd(name).exec()
  │  停止 & 删除容器       │  client.removeContainerCmd(name).exec()
  └──────────────────────┘  ← 在 finally 块中执行，确保清理
```

### 5.3 各命令类详解

**`Pull`**：调用 `client.pullImageCmd(img).exec(new PullCallback(out)).awaitCompletion(10, MINUTES)`。`PullCallback` 继承 `PullImageResultCallback`，在 `onNext()` 中将进度信息追加到 `LinkedList<String>`。10 分钟超时是硬编码的权宜之计（源码中有 `@todo` 标注）。

**`Start`**：用 `sleep 1800` 作为容器入口命令，让容器保持运行 30 分钟。通过 `withName(name)` 给容器一个显式名称（由 `ContainerName` 从 YAML 文件名 + 时间戳生成），供后续 `ExecTty` 和 `Remove` 引用。

**`ExecTty`**：将命令字符串按空格拆分为 token 数组（`new Splitted(cmd, " ")`），创建 exec 实例后将 stdout 和 stderr 合并捕获到同一个 `ByteArrayOutputStream`。`withTty(tty)` 参数：setup 指令传 `true`，测试命令传 `false`。

**`Remove`**：先 `stop` 后 `remove`，两步操作确保容器完全清理。位于 `finally` 块中，即使测试抛出异常也会执行。

### 5.4 命令输出捕获

```
CmdOutput (接口)
    ├── text()     → 原始输出字符串
    └── byLines()  → 按行拆分的列表

实现层次：
    TextCmdOutput   ← 核心实现，持有 Scalar<String>，按 \n 拆分
    CmdOutputEnvelope ← Envelope 基类
        ├── CmdOutputOf     ← 从 java.lang.Process 读取 stdout
        └── TimedCmdOutput  ← 装饰器，在 byLines() 末尾追加 "Elapsed: Xs"
```

### 5.5 容器命名策略

`ContainerName` 从 `Arg<File>` 中提取 YAML 文件名（去掉扩展名），拼接格式化的时间戳：

```
image-tests + 20190315-14-30-22 → "image-tests-20190315-14-30-22"
```

同一个 `Text name` 实例在 `Start`、`ExecTty`、`Remove` 之间共享，确保操作同一个容器。

---

## 6. 测试输出格式化

> 源码位置：`test/`、`test/outcome/`、`test/output/`、`test/output/std/`

### 6.1 测试结果模型

```
TestOutcome (单个测试结果，接口)
    ├── successful()           → 是否通过
    ├── scenario()             → 场景名
    ├── cmd()                  → Docker 命令
    ├── rawOutput()            → 原始 Docker 输出
    ├── expectedConditions()   → 所有期望谓词
    └── failedConditions()     → 失败的谓词

    实现：TestOutcomeOf
        successful() = failedConditions().isEmpty()

TestingOutcome (聚合结果，接口，extends Iterable<TestOutcome>)
    ├── successful()   → 所有测试是否全部通过
    └── report(outputs) → 输出报告，失败时抛 TestingFailedException

    实现：TestingOutcomeOf extends CollectionEnvelope<TestOutcome>
        successful() = new And(TestOutcome::successful, tests)  // Cactoos And
```

### 6.2 `TestOf`——单个测试的执行逻辑

```java
public TestOutcome execute() {
    // 1. 执行 Docker 命令，获取原始输出
    String output = this.process.execute().text();
    // 2. 过滤出失败的谓词
    Collection<TgOutputPredicate> failed = new StickyList<>(
        new Filtered<>(t -> !t.test(output), this.test.output().value())
    );
    // 3. 组装结果
    return new TestOutcomeOf(this.test, output, failed);
}
```

`TestOf` 同时实现 `Callable<TestOutcome>`，`call()` 直接委托给 `execute()`，使其可被 `ExecutorService.invokeAll()` 调度。

### 6.3 Output 接口与三种实现

```java
public interface Output {
    void print(TestingOutcome outcome);
}
```

#### 6.3.1 StdOutput（控制台输出）

控制台输出通过 ANSI 转义码实现彩色文本：

- **通过的测试** → `MsgPassed`：`"> 场景名 PASSED"`，其中 PASSED 为 `GreenText`（绿色）
- **失败的测试** → `MsgFailed`：多行详细报告

`MsgFailed` 的输出结构：

```
> curl version is 7.xxx FAILED          ← 场景名 + 红色 FAILED
  command: "curl --version"              ← 执行的命令
  output:  "curl 7.52.1 ..."            ← 原始 Docker 输出（每 90 字符换行）
  expected output:                       ← 所有期望谓词
    startsWith "curl 7."
    contains   "AsynchDNS"
  mismatch:                              ← 失败的谓词
    contains   "missing-text"
```

测试全部结束后打印汇总行：`"Testing successful."` (绿色) 或 `"Testing failed."` (红色)。

所有行以 4 空格缩进（可配置）输出到 `PrintStream`（默认 `System.out`）。

#### 6.3.2 XmlOutput（JUnit XML 报告）

使用 Xembly 库构建 XML 文档，输出 JUnit 兼容格式：

```xml
<report format-version="1.0">
  <image>openjdk:9.0.1-11</image>
  <tests overall-status="passed">
    <test>
      <scenario>java version is 1.9</scenario>
      <status>passed</status>
      <expectedThatOutput>
        <contains>openjdk version "9.0.1"</contains>
        <contains>build 9.0.1+11-Debian</contains>
      </expectedThatOutput>
      <docker>
        <command>java -version</command>
        <output>openjdk version "9.0.1" ...</output>
        <failed/>
      </docker>
    </test>
  </tests>
</report>
```

输出文件路径和格式版本从应用属性文件读取（`output.xml.file`、`output.xml.version`）。

#### 6.3.3 HtmlOutput（HTML 报告——未实现）

`print()` 抛出 `UnsupportedOperationException`。源码中有 `@todo #24:4h` 标注，是待实现的功能。

#### 6.3.4 三种格式对比

| 维度 | StdOutput | XmlOutput | HtmlOutput |
|---|---|---|---|
| 输出目标 | `PrintStream` (控制台) | 文件 (`FileWriter`) | - |
| 格式 | 带 ANSI 颜色的纯文本 | JUnit 兼容 XML | - |
| 实现状态 | 完整 | 完整 | 未实现 (stub) |
| 适用场景 | 开发调试、CI 日志 | CI 系统集成 (Jenkins 等) | 人类可读报告 |
| 构建工具 | 字符串拼接 + `GreenText`/`RedText` | Xembly `Directives` | - |

### 6.4 报告触发与失败处理

`TestingOutcomeOf.report()` 的逻辑：

```java
public void report(Iterable<Output> outputs) {
    for (Output output : outputs) {
        output.print(this);           // 依次调用每种输出格式
    }
    if (!this.successful()) {
        throw new TestingFailedException();  // 有任何测试失败则抛出
    }
}
```

这意味着即使有测试失败，所有输出格式都会先完成打印，然后才抛出异常。

---

## 7. 端到端执行流程

```
                            用户命令行
    java -jar app.jar -f tests.yml -i openjdk:9 --threads 4 -o xml
                                │
                                ▼
                          App.main()
                    ┌─────────────────────┐
                    │ args 为空? → 打印 Help │
                    └─────────┬───────────┘
                              ▼
                          App.start()
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
      YmlFileOf("-f")   ImageOf("-i")    ConcurrentTreads
      → Arg<File>       → Arg<String>   → Arg<Integer>
            │                                   │
     ┌──────┴──────┐                     TimeoutPerThread
     ▼             ▼                     → Arg<Timeout>
  YmlTags      ContainerName                    │
  → Arg<Tags>  → Arg<Text>              OutputOf("-o")
     │                                   → Arg<Collection<Output>>
     ▼
  校验: file 已指定? tests 非空?
     │
     ▼
  打印 Logo + 场景数量
     │
     ▼
  Concurrent(timeout, threads)   ← try-with-resources
     │
     ▼ execute(image, container, tags)
     │
     ├─ Pull(image)              ← 拉取镜像
     ├─ Start(image, container)  ← 创建 & 启动容器
     ├─ ExecTty(setup指令) × N   ← 串行初始化
     │
     ├─ invokeAll(                ← 并发执行
     │    TestOf(test1, ExecTty(cmd1)),
     │    TestOf(test2, ExecTty(cmd2)),
     │    ...
     │  )
     │    │
     │    ▼ TimingOut: future.get(timeout)
     │    │
     │    ▼ TestingOutcomeOf(results)
     │
     └─ Remove(container)        ← finally: 清理容器
           │
           ▼
     testingOutcome.report(outputs)
           │
           ├─ StdOutput.print()  → 控制台彩色输出
           ├─ XmlOutput.print()  → JUnit XML 文件
           │
           └─ 有失败? → throw TestingFailedException
                              │
                              ▼
                        App.main() catch
                        RuntimeOf.shutdownWith(-1)
```

### 退出码

| 退出码 | 含义 |
|---|---|
| 0 | 所有测试通过 |
| -1 | 至少一个测试失败 (`TestingFailedException`) |
| -2 | YAML 格式错误 (`YmlFormatException`) |
| -3 | 缺少必需的 CLI 参数 (`CmdArgNotFoundException`) |
| -4 | 未预期的运行时错误 |

---

## 8. 扩展指南

### 8.1 添加新的输出格式

例如，添加 JSON 输出：

**1. 实现 `Output` 接口：**

```java
public final class JsonOutput implements Output {
    private final Writer writer;

    public JsonOutput(Writer writer) {
        this.writer = writer;
    }

    @Override
    public void print(TestingOutcome outcome) {
        // 遍历 outcome（它是 Iterable<TestOutcome>）
        for (TestOutcome test : outcome) {
            // test.successful(), test.scenario(), test.cmd(),
            // test.rawOutput(), test.failedConditions()
        }
        // 写入 JSON 到 writer
    }
}
```

**2. 在 `OutputOf` 中注册格式名：**

在 `OutputOf` 构造器中找到构建 `Map<String, Output>` 的地方，添加：

```java
map.put("json", new JsonOutput(new FileWriter("results.json")));
```

之后用户即可通过 `-o json` 或 `-o xml,json` 使用。

### 8.2 添加新的断言谓词

例如，添加 `notContains` 谓词：

**1. 在 `TagsOf.YmlTestOutput` 中添加字段：**

```java
public Set<String> notContains;  // SnakeYAML 通过反射填充
```

**2. 在 `TagsOf.YmlTest.tagOutput()` 中传递新字段到 `TgOutputOf`。**

**3. 在 `TgOutputOf` 构造器中添加映射：**

```java
new TgOutputPredicateOf("notContains", expected, (actual, exp) -> !actual.contains(exp))
```

**4. 在 YAML 中即可使用：**

```yaml
output:
  notContains: "ERROR"
```

### 8.3 理解测试用例编写要点

- **`assume`** 是场景描述，纯粹用于报告展示，不影响执行逻辑。
- **`cmd`** 中的命令字符串会按空格拆分为 token 数组传给 Docker exec API，因此复杂命令（管道、重定向）需要用 `sh -c "..."` 包装。
- **`output`** 中的断言是对 Docker 命令的**完整 stdout+stderr 合并输出**进行匹配，不是逐行匹配。
- **`setup`** 指令以 TTY 模式串行执行，适合安装依赖等初始化操作。
- 所有测试共享**同一个容器**，setup 指令的副作用对所有测试可见。

### 8.4 关键类快速索引

| 你想了解... | 看这个类 |
|---|---|
| 主流程 | `App.java:128` (`start()` 方法) |
| 参数如何解析 | `ArgEnvelope.java` + 具体参数类 |
| YAML 如何变成对象 | `TagsOf.java`（含内部类 `YmlFile`、`YmlTest`、`YmlTestOutput`） |
| 并发如何编排 | `Concurrent.java:125` (`execute()` 方法) |
| 单个测试如何执行 | `TestOf.java:69` (`execute()` 方法) |
| Docker 命令如何发出 | `process/docker/cmd/` 下的四个类 |
| 控制台输出如何格式化 | `StdOutput.java` + `MsgPassed.java` / `MsgFailed.java` |
| XML 报告如何生成 | `XmlOutput.java` |
