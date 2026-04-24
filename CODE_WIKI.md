# NekoObfuscator Code Wiki

## 1. 项目概述

NekoObfuscator 是一个先进的 Java 字节码混淆器，旨在通过多种混淆技术保护 Java 应用程序的代码安全。它采用三层中间表示（IR）架构，支持控制流平坦化、异常控制流、字符串加密、数字加密、原生代码翻译等多种混淆技术。

### 主要特性

- **三层 IR 架构**：L1 (ASM 树) / L2 (CFG + SSA) / L3 (C-IR)
- **控制流平坦化**：ZKM 风格尾链、try-catch 加权、入口点增强
- **异常控制流**：使用 `NekoFlowException` 伪装跳转
- **不透明谓词**：算术 / 数组 / HashCode / 线程 四类谓词
- **字符串加密**：基于 INVOKEDYNAMIC + 动态密钥派生 + 合成字段 `__e<n>`
- **数字加密**：用可逆运算与动态派生密钥替换数字常量
- **InvokeDynamic 调用重写**：将普通方法调用重写为 `INVOKEDYNAMIC`
- **栈操作混淆**：冗余 DUP / POP 插桩
- **高级 JVM 技巧**：死代码、重叠异常处理器、假源码名、本地变量表扰动
- **原生代码翻译**：选定方法 → C-IR → Zig 工具链 → `.so` / `.dll`
- **资源加密**：默认 AES-256-GCM
- **动态密钥派生**：SipHash 风格混合 + MurmurHash3 `fmix64`，按 CLASS → METHOD → INSTRUCTION → CONTROL_FLOW 分层派生
- **预设驱动**：LIGHT / STANDARD / AGGRESSIVE / PARANOID

## 2. 项目架构

### 2.1 整体架构

NekoObfuscator 采用模块化架构，由多个相互协作的模块组成。核心流程是将输入 JAR 解析到可结构化修改的 L1 层，在需要时提升到 L2 层（CFG + SSA）做分析、再降回 L1；选定方法则进一步翻译到 L3 层（C-IR）交给原生工具链。

```
┌────────────┐  parse   ┌────────────┐  lift   ┌────────────┐  translate  ┌────────────┐
│ Input .jar │ ───────▶ │   L1 IR    │ ──────▶ │   L2 IR    │ ─────────▶ │   L3 IR    │
│ (bytecode) │          │ ASM tree   │         │ CFG + SSA  │             │  C-IR      │
└────────────┘          └────────────┘         └────────────┘             └────────────┘
                               │                      │                         │
                               ▼                      ▼                         ▼
                    ┌──────────────────┐   ┌───────────────────┐     ┌────────────────────┐
                    │  Transform Passes│   │  Flow Analyses    │     │  C Code Generator  │
                    │  (L1-level)      │   │  dom / live / SSA │     │  + Zig toolchain   │
                    └──────────────────┘   └───────────────────┘     └────────────────────┘
                               │
                               ▼
                    ┌──────────────────────────────────────────────────────────────┐
                    │  Post-pass cleanup → Runtime injection → Output .jar         │
                    │  (MASTER_SEED patched per build, 8 runtime classes embedded) │
                    └──────────────────────────────────────────────────────────────┘
```

### 2.2 模块拓扑

```
neko-api  ──┬──▶ neko-config ─┐
            │                 │
            ├──▶ neko-core ───┼──▶ neko-transforms ─┐
            │                 │                     │
            │                 └──▶ neko-native ─────┤
            │                                       │
            └──▶ neko-runtime   (injected, no deps on others)
                                                    │
                                                    ▼
                                               neko-cli (shadow jar)
```

## 3. 核心模块

### 3.1 neko-api

**职责**：提供注解和接口，定义混淆器的核心抽象。

**关键类和接口**：

- **注解**：
  - `@Obfuscate`：标记需要混淆的类或方法
  - `@DoNotObfuscate`：标记不需要混淆的类或方法
  - `@NativeTranslate`：标记需要翻译为原生代码的类或方法

- **接口**：
  - `TransformPass`：所有变换的基础接口
  - `TransformContext`：变换上下文
  - `TransformPhase`：变换阶段枚举
  - `IRLevel`：IR 层级枚举
  - `ObfuscationConfig`：混淆配置

### 3.2 neko-config

**职责**：负责 YAML 配置文件的解析、验证和预设解析。

**关键类**：

- `ConfigParser`：解析 YAML 配置文件
- `ConfigValidator`：验证配置的有效性
- `PresetResolver`：解析预设配置
- `PatternMatcher`：匹配类和方法的模式

### 3.3 neko-core

**职责**：实现核心功能，包括三层 IR、JAR I/O、类层级、Pass 注册与调度。

**关键类**：

- **IR 相关**：
  - `L1Class`, `L1Method`, `L1Field`, `L1Annotation` (L1 层)
  - `ControlFlowGraph`, `BasicBlock`, `CFGEdge`, `DominatorTree`, `PhiNode`, `SSAForm`, `SSAValue`, `DefUseChain`, `LivenessAnalysis` (L2 层)
  - `CBlock`, `CExpression`, `CFunction`, `CStatement`, `CType`, `CVariable` (L3 层)
  - `L1ToL2Lifter`, `L2ToL1Lowerer` (IR 转换)

- **JAR I/O**：
  - `JarInput`：读取输入 JAR
  - `JarOutput`：写入输出 JAR
  - `ClassHierarchy`：构建类层级
  - `ClasspathResolver`：解析类路径
  - `ResourceEntry`：资源条目

- **Pipeline**：
  - `ObfuscationPipeline`：主混淆流水线
  - `PassRegistry`：Pass 注册
  - `PassScheduler`：Pass 调度
  - `PipelineContext`：流水线上下文

- **工具类**：
  - `AsmUtil`：ASM 工具
  - `ByteUtil`：字节工具
  - `DescriptorUtil`：描述符工具
  - `InsnUtil`：指令工具
  - `RandomUtil`：随机工具

### 3.4 neko-transforms

**职责**：实现各种混淆变换。

**关键类**：

- **控制流相关**：
  - `ControlFlowFlatteningPass`：控制流平坦化
  - `ControlFlowObfuscationPass`：控制流混淆
  - `ExceptionObfuscationPass`：异常控制流
  - `ExceptionReturnPass`：异常返回
  - `OpaquePredicateGenerator`：不透明谓词生成

- **数据相关**：
  - `StringEncryptionPass`：字符串加密
  - `NumberEncryptionPass`：数字加密

- **调用相关**：
  - `InvokeDynamicPass`：InvokeDynamic 调用重写

- **结构相关**：
  - `OutlinerPass`：代码外提
  - `StackObfuscationPass`：栈操作混淆

- **高级技巧**：
  - `AdvancedJvmPass`：高级 JVM 技巧

### 3.5 neko-native

**职责**：实现 JVM 方法到原生代码的翻译。

**关键类**：

- **翻译**：
  - `NativeTranslator`：原生翻译器
  - `OpcodeTranslator`： opcode 翻译
  - `NativeTranslationSafetyChecker`：安全检查

- **代码生成**：
  - `CCodeGenerator`：C 代码生成
  - `NativeBuildEngine`：原生构建引擎
  - `SymbolTableGenerator`：符号表生成

- **资源**：
  - `ResourceEncryptor`：资源加密

- **发射**：
  - `AssemblyStubEmitter`：汇编存根发射
  - `BootstrapEmitter`：引导发射
  - `CEmissionContext`：C 发射上下文
  - `EntryPatchEmitter`：入口补丁发射
  - `ImplBodyEmitter`：实现体发射
  - `JniOnLoadEmitter`：JNI OnLoad 发射
  - `ManifestEmitter`：清单发射
  - `Wave1RuntimeEmitter`：Wave1 运行时发射
  - `Wave2FieldLdcEmitter`：Wave2 字段 LDC 发射
  - `Wave3InvokeStaticEmitter`：Wave3 静态调用发射
  - `Wave4aRuntimeApiEmitter`：Wave4a 运行时 API 发射

### 3.6 neko-runtime

**职责**：提供注入到输出 JAR 的运行时库。

**关键类**：

- `NekoBootstrap`：所有 INVOKEDYNAMIC 的 BSM 集散地
- `NekoKeyDerivation`：分层派生密钥
- `NekoStringDecryptor`：字符串解密
- `NekoFlowException`：作为控制流跳板的专用异常类型
- `NekoContext`：运行时单例，缓存派生密钥、类加载句柄、原生库句柄
- `NekoClassLoader`：动态类加载器
- `NekoNativeLoader`：加载原生库
- `NekoResourceLoader`：解密资源

### 3.7 neko-cli

**职责**：提供命令行接口。

**关键类**：

- `Main`：主入口
- `ObfuscateCommand`：混淆命令
- `InfoCommand`：信息命令

### 3.8 neko-test

**职责**：提供测试用例。

**关键类**：

- `ObfuscationIntegrationTest`：混淆集成测试
- `NativeObfuscationIntegrationTest`：原生混淆集成测试
- `CCodeGeneratorTest`：C 代码生成测试
- `NativeTranslationSafetyCheckerTest`：原生翻译安全检查测试
- `NekoLoaderShapeTest`：Neko 加载器形状测试
- `OpcodeTranslatorUnitTest`：Opcode 翻译单元测试

## 4. 核心流程

### 4.1 混淆流水线

`ObfuscationPipeline.execute(inputJar, outputJar)` 的大致流程：

1. **读取输入 JAR**：使用 `JarInput` 解析输入 JAR 到 `List<L1Class>` 和 `List<ResourceEntry>`。

2. **构建类层级**：使用 `ClassHierarchy` 和 `ClasspathResolver` 构建类层级。

3. **创建流水线上下文**：初始化 `PipelineContext`，包含类、层级、资源、配置和主种子。

4. **调度和过滤 Pass**：根据配置启用 Pass，并使用 `PassScheduler` 进行拓扑排序。

5. **执行 Pass**：对每个启用的 Pass，遍历所有类和方法，执行变换。

6. **清理字节码**：移除不可达代码、清理 try-catch 块、重新计算 maxLocals。

7. **注入运行时**：注入必要的运行时类，并补丁 `MASTER_SEED`。

8. **原生编译**：如果启用了原生翻译，执行原生编译阶段。

9. **写入输出 JAR**：使用 `JarOutput` 写入混淆后的类和资源。

### 4.2 控制流平坦化流程

`ControlFlowFlatteningPass.transformMethod()` 的大致流程：

1. **检查适用性**：检查方法是否适合进行控制流平坦化。

2. **构建 CFG**：使用 `PipelineContext.getCFG()` 获取方法的控制流图。

3. **分配状态**：为每个基本块分配随机状态编号。

4. **计算流密钥**：为每个基本块计算流密钥。

5. **分析栈和局部变量**：分析每个基本块的栈状态和局部变量状态。

6. **构建新指令**：构建包含状态机的新指令列表。

7. **发射状态机**：构建 switch 语句作为状态分发器。

8. **处理异常处理器**：处理异常处理器块。

9. **生成尾链**：生成 ZKM 风格的尾链。

10. **更新方法**：更新方法的指令、局部变量和 try-catch 块。

## 5. 配置系统

### 5.1 配置结构

配置文件采用 YAML 格式，主要包含以下部分：

```yaml
version: 1
preset: STANDARD
transforms:
  controlFlowFlattening: { enabled: true, intensity: 0.6 }
  stringEncryption:      { enabled: true, intensity: 1.0 }
  # 其他 transform...
native:
  enabled: false
  # 其他原生配置...
keys:
  masterSeed: auto
  # 其他密钥配置...
rules:
  # 规则...
```

### 5.2 预设

NekoObfuscator 提供四种预设：

| Transform ID | LIGHT | STANDARD | AGGRESSIVE | PARANOID |
|---|---|---|---|---|
| `stringEncryption`       | 1.0 | 1.0 | 1.0 | 1.0 |
| `numberEncryption`       | 1.0 | 1.0 | 1.0 | 1.0 |
| `controlFlowFlattening`  | — | 0.6 | 0.8 | 1.0 |
| `opaquePredicates`       | — | 0.6 | 0.8 | 1.0 |
| `invokeDynamic`          | — | 0.6 | 0.8 | 1.0 |
| `exceptionObfuscation`   | — | — | 0.6 | 0.8 |
| `exceptionReturn`        | — | — | 0.6 | 0.8 |
| `outliner`               | — | — | 0.5 | 0.8 |
| `stackObfuscation`       | — | — | 0.5 | 1.0 |
| `advancedJvm`            | — | — | — | 1.0 |

### 5.3 规则系统

规则系统允许按类名/方法名覆写默认配置：

```yaml
rules:
  - match: "com.example.sensitive.**"
    exclude: false
    transforms:
      controlFlowFlattening: { enabled: true, intensity: 1.0 }
      stringEncryption:      { enabled: true, intensity: 1.0 }

  - match: "com.example.model.*"
    exclude: true  # 完全跳过
```

## 6. 密钥系统

### 6.1 密钥派生

NekoObfuscator 使用分层密钥派生系统：

```
MASTER_SEED (64-bit, patched per build)
        │
        ▼
   ┌─────────────────────────────────────────┐
   │ SipHash-style mix                       │
   │   x *= 0x9E3779B97F4A7C15  // golden φ  │
   │   x  = rotl(x, 31)                      │
   │   x *= 0xBF58476D1CE4E5B9               │
   └──────────────────┬──────────────────────┘
                      ▼
   ┌─────────────────────────────────────────┐
   │ MurmurHash3 fmix64 finalizer            │
   │   x ^= x >>> 33                         │
   │   x *= 0xFF51AFD7ED558CCD               │
   │   x ^= x >>> 33                         │
   │   x *= 0xC4CEB9FE1A85EC53               │
   │   x ^= x >>> 33                         │
   └──────────────────┬──────────────────────┘
                      ▼
       ┌────────────────────────────────────┐
       │ Layered derivation                 │
       │ CLASS_KEY    = mix(MASTER, hash(class))        │
       │ METHOD_KEY   = mix(CLASS,  hash(name + desc))  │
       │ INSN_KEY     = mix(METHOD, salt)               │
       │ FLOW_KEY     = mix(METHOD, flowMode)           │
       └────────────────────────────────────┘
```

### 6.2 密钥应用

- **字符串加密**：使用 `INSN_KEY` 加密字符串常量
- **数字加密**：使用 `INSN_KEY` 加密数字常量
- **控制流平坦化**：使用 `FLOW_KEY` 生成状态和混淆逻辑
- **原生翻译**：使用 `METHOD_KEY` 生成原生代码的混淆逻辑

## 7. 运行时系统

### 7.1 运行时类

NekoObfuscator 会将以下运行时类注入到输出 JAR 中：

- `NekoBootstrap`：处理 INVOKEDYNAMIC 引导方法
- `NekoKeyDerivation`：派生密钥
- `NekoStringDecryptor`：解密字符串
- `NekoFlowException`：控制流异常
- `NekoContext`：运行时上下文
- `NekoClassLoader`：类加载器
- `NekoNativeLoader`：加载原生库
- `NekoResourceLoader`：加载资源

### 7.2 运行时工作原理

1. **字符串解密**：当首次调用包含加密字符串的方法时，`NekoBootstrap.bsmString()` 会被调用，使用派生的密钥解密字符串并缓存结果。

2. **控制流**：`NekoFlowException` 用于实现异常控制流，`NekoContext` 用于存储当前流密钥。

3. **原生库加载**：`NekoNativeLoader` 从 JAR 中提取并加载原生库。

4. **资源加载**：`NekoResourceLoader` 解密并加载加密的资源。

## 8. 原生翻译系统

### 8.1 工作原理

1. **选择方法**：根据配置或注解选择要翻译的方法。

2. **翻译为 C-IR**：将 JVM 字节码翻译为 C-IR。

3. **生成 C 代码**：使用 `CCodeGenerator` 生成 C 代码。

4. **编译为原生库**：使用 Zig 工具链编译为 `.so` / `.dll`。

5. **打包到 JAR**：将原生库打包到输出 JAR 中。

6. **运行时加载**：使用 `NekoNativeLoader` 在运行时加载原生库。

### 8.2 支持的平台

- `LINUX_X64`
- `LINUX_AARCH64`
- `WINDOWS_X64`
- `MACOS_X64`
- `MACOS_AARCH64`

## 9. 项目运行

### 9.1 构建

```bash
# Unix / macOS / WSL
./gradlew :neko-cli:shadowJar

# Windows (PowerShell / CMD)
.radlew.bat :neko-cli:shadowJar
```

产物：`neko-cli/build/libs/neko-cli-<version>-all.jar`

### 9.2 运行

```bash
# 查看内置帮助
java -jar neko-cli/build/libs/neko-cli-*-all.jar --help

# 混淆一个 JAR
java -jar neko-cli/build/libs/neko-cli-*-all.jar obfuscate \
     --config test-jars/full-obfuscation.yml \
     --input  path/to/input.jar \
     --output path/to/output.jar

# 查看配置 / 构建信息
java -jar neko-cli/build/libs/neko-cli-*-all.jar info \
     --config test-jars/full-obfuscation.yml
```

### 9.3 运行测试

```bash
./gradlew :neko-test:test
```

## 10. 扩展点

### 10.1 新增一个 Pass

1. 继承 `TransformPass` 接口
2. 在 `neko-transforms` 下新建包
3. 在 `ObfuscateCommand.registerPasses()` 中注册

### 10.2 自定义预设

在 `PresetResolver` 中添加枚举分支，保持向后兼容。

### 10.3 支持新的原生目标

扩展 `NativeBuildEngine.targetTriple(...)` 与 `NativeConfig.Target`。

### 10.4 替换运行时类

放入 `neko-runtime` 并在 `ObfuscationPipeline#injectRuntime()` 的拷贝列表中登记，仅依赖 Java 8 API。

### 10.5 新密钥混合函数

修改 `KeyConfig.mixingAlgorithm` 枚举，同时更新 `neko-runtime/NekoKeyDerivation` 的对应实现。

## 11. 依赖关系

| 模块 | 依赖 |
|---|---|
| `neko-api` | — |
| `neko-config` | `neko-api`, snakeyaml |
| `neko-core` | `neko-api`, ASM 9.7.1, slf4j |
| `neko-transforms` | `neko-core` |
| `neko-native` | `neko-core` |
| `neko-runtime` | —（仅 JDK API） |
| `neko-cli` | 全部, picocli |
| `neko-test` | `neko-cli` + JUnit 5 |

## 12. 项目状态

**早期阶段 (Early Stage / Work in Progress)**：接口、配置格式、甚至 IR 形状都可能在任意版本发生不兼容变更，请勿用于生产。

## 13. 许可

本项目基于 **GNU General Public License v3.0** 发布。

## 14. 总结

NekoObfuscator 是一个功能强大的 Java 字节码混淆器，采用三层 IR 架构，支持多种混淆技术。它的模块化设计使得扩展和定制变得容易，而预设系统则提供了不同强度的混淆配置。通过原生代码翻译和资源加密等高级功能，NekoObfuscator 为 Java 应用程序提供了全面的保护。

虽然项目仍处于早期阶段，但它已经实现了许多高级混淆技术，并且具有良好的可扩展性。随着项目的发展，它有望成为 Java 代码保护的重要工具。