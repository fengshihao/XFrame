# 在其他 Android 项目中安装 XFrame Lint

XFrame Lint 是自定义 Android Lint 检查器，用于自动发现 UI/Logic 分层违规（如 Logic 包引用 UI 类）。

发布产物是 `xframe_lint_aar` 模块：一个几乎为空的 Android Library AAR，通过 `lintPublish` 打包 `xframelint` 检测器。消费方用 **`lintChecks`** 依赖接入（不要用 `compileOnly` 或 `implementation`）。

## 前置要求

| 项目 | 要求 |
| --- | --- |
| Android Gradle Plugin | **3.4+**（支持 `lintChecks`） |
| 包结构约定 | 代码包名包含 `.logic`、`.ui` 等（见下方「自定义规则」） |
| JDK（构建 XFrame 源码时） | **JDK 8–11**（本仓库 AGP 4.0 / Gradle 6.5） |

## 方式一：JitPack 远程依赖（推荐）

最省事，适合大多数外部 Android 项目。

### 1. 添加 JitPack 仓库

**项目级** `settings.gradle`（Gradle 7+）或 `build.gradle`（旧版）：

```gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

旧版 `allprojects { repositories { ... } }` 写法：

```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

### 2. 在模块中添加 lintChecks

在 **app** 模块，以及需要检查的每个 **Android library** 模块的 `build.gradle` 中：

```gradle
dependencies {
    // 其他依赖 ...

    lintChecks 'com.github.fengshihao.XFrame:xframe_lint_aar:1.0.0'
}
```

将 `1.0.0` 替换为 [XFrame Releases](https://github.com/fengshihao/XFrame/releases) 中的 tag，或使用 commit hash：

```gradle
lintChecks 'com.github.fengshihao.XFrame:xframe_lint_aar:36fe544'
```

### 3. 一键 apply 脚本（可选）

把本仓库 `gradle/xframe-lint-install.gradle` 复制到你的项目，或在有网络时：

```gradle
// app/build.gradle 末尾
apply from: rootProject.file('gradle/xframe-lint-install.gradle')
```

### 4. 验证安装

```bash
./gradlew :app:lint
```

在 Android Studio 中，Logic 文件若 `import` 了 UI 类，编辑器会标红并显示 `DoNotUseViewInLogic`。

---

## 方式二：Git Submodule / 本地 Composite Build

适合需要修改 lint 规则、或无法访问 JitPack 的团队。

### 1. 引入 XFrame 源码

```bash
git submodule add https://github.com/fengshihao/XFrame.git third_party/XFrame
```

### 2. 在 settings.gradle 中包含 lint 模块

```gradle
include ':xframelint', ':xframe_lint_aar'
project(':xframelint').projectDir = file('third_party/XFrame/xframelint')
project(':xframe_lint_aar').projectDir = file('third_party/XFrame/xframe_lint_aar')
```

### 3. 各 Android 模块添加依赖

```gradle
dependencies {
    lintChecks project(':xframe_lint_aar')
}
```

---

## 方式三：仅使用 lint JAR（无 AAR 包装）

适合极简集成或 CI 脚本。

### 1. 构建 JAR

在 XFrame 仓库根目录（需 JDK 8–11）：

```bash
./gradlew :xframelint:jar
# 产物：xframelint/build/libs/xframelint.jar
```

### 2. 复制并引用

```bash
mkdir -p your-project/tools
cp xframelint/build/libs/xframelint.jar your-project/tools/
```

```gradle
dependencies {
    lintChecks files('tools/xframelint.jar')
}
```

---

## 当前已实现的规则

| Issue ID | 严重级别 | 说明 |
| --- | --- | --- |
| `DoNotUseViewInLogic` | Error | 包名含 `.logic` 的文件不得 import `.ui`/`.view`/`.fragment`/`.activity`/`.widget` 或 `android.view.*` |

## 自定义规则 / 包名

默认通过包名片段匹配（见 `xframelint/.../Utils.java`）：

```java
private static final String[] LOGIC_PATH = { ".logic" };
private static final String[] UI_PATH = {
    ".ui", ".view", ".fragment", ".activity", ".widget"
};
```

若你的项目使用不同命名（如 `presentation` / `domain`），fork 后修改上述数组，再按方式二或方式三接入。

## 常见问题

### Q: 加了依赖但 Lint 不报错？

1. 确认用的是 **`lintChecks`**，不是 `compileOnly` 或 `implementation`
2. 对 library 模块也要加 `lintChecks`（不仅 app）
3. 执行 `./gradlew clean :app:lint`
4. Android Studio：**File → Invalidate Caches**

### Q: JitPack 构建失败？

XFrame 需要 JDK 11 构建。JitPack 已通过根目录 `jitpack.yml` 指定 `openjdk11`。

### Q: 与现有 Lint 配置冲突？

可在 `lint.xml` 中按 issue id 调整级别：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<lint>
    <issue id="DoNotUseViewInLogic" severity="error" />
</lint>
```

### Q: AGP 8+ / Kotlin 项目能用吗？

可以。`lintChecks` 与语言无关，只检查 import 语句。确保 AGP >= 3.4 即可。

---

## AI Agent 安装检查清单

为外部项目实施分层 lint 时，按顺序执行：

1. 确认项目 AGP >= 3.4
2. 添加 JitPack 仓库（或 submodule 本地模块）
3. 在 **app + 所有 feature library** 的 `build.gradle` 添加 `lintChecks`
4. 确认包结构使用 `.logic` / `.ui` 命名（或已 fork 自定义 `Utils.java`）
5. 运行 `./gradlew lint` 验证
6. 在 IDE 中故意写一条违规 import，确认 `DoNotUseViewInLogic` 出现
