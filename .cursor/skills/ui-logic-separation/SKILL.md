---
name: ui-logic-separation
description: Develop Android/client features with strict UI and Logic layer separation (XFrame philosophy). Use when implementing features, refactoring modules, reviewing architecture, installing xframelint checks in other Android projects, or checking whether code belongs in ui/, logic/, or api/.
---

# UI 与 Logic 分离开发

用**包结构 + 依赖方向**落实一个简单理念：**UI 代码和 Logic 代码分开**。不绑定 MVC、MVP、MVVM 等具体框架名称；重点是让 Logic 可独立存在、可测试，UI 只负责展示与用户交互。

## 核心理念

| 原则 | 含义 |
| --- | --- |
| 按职责分包 | 所有 UI 相关代码放 `ui/`；所有非 UI 代码放 `logic/` |
| 单向依赖 | UI → api（接口/DTO）→ Logic；Logic **绝不**依赖 UI |
| 推变拉显 | Logic 通过 Listener 通知变化；UI 订阅后自行更新视图 |
| 双模型 | Logic 用领域/数据模型；UI 用展示模型，在 UI 层做转换 |

与 Google 关于 ViewModel 的建议一致：Logic 不感知 Android 视图类；Activity/Fragment 中只保留最少的胶水代码。

## 何时使用本 Skill

- 新增功能模块或页面
- 判断一段代码应放在哪一层
- 重构混杂了业务逻辑的 Activity/Fragment
- Code review 时检查分层是否合规
- 为其他 Android 项目安装 `xframelint` 检查器

## 模块目录结构

每个功能模块（如 `album`）推荐结构：

```
<module>/
  api/          # 对外契约：interface、Listener、纯数据类型
  logic/        # 业务逻辑、IO、网络、状态管理
    model/      # Logic 层数据模型（无 View/Layout 依赖）
  ui/           # Activity、Fragment、ViewHolder、UIModel、动画/样式
```

- `api/` 是 UI 与 Logic 之间的**唯一合法桥梁**
- `api/` 中只允许：interface、Listener 接口、数据类/DTO、以及 `final` 工具类
- 模块入口（如 `AlbumAPI`）可放在模块根包，负责装配与启动 UI

## 什么放哪一层

### `logic/` — 非 UI 的一切

- 业务规则、状态机、用例编排
- 数据库、文件、网络、线程调度
- 领域模型（如 `AlbumMediaItem`）
- 异步任务与结果封装（如 `AlbumLoaderResult`）

**禁止**：`android.view.*`、`android.widget.*`、`Activity`/`Fragment`/`View`、本模块或其他模块的 `ui` 包、布局资源 `R.layout.*`（展示决策除外）。

### `ui/` — 一切与用户可见/可交互相关

- Activity、Fragment、自定义 View、ViewHolder
- 布局绑定、列表适配、动画、字体、颜色、Toast/Dialog
- UI 展示模型（如 `AlbumItemUIModel`，可持有 `layoutId`）
- ViewController（复杂列表/编辑器 UI 的协调器）

**允许引用**：`api/` 中的 interface 与 Listener；`logic/model/` 中的 DTO（用于转换为 UIModel）。

**禁止**：直接 `import` `logic/` 下的实现类（如 `AlbumProject`、`AlbumSqlTool`）。只通过 `IAlbumProject` 等接口交互。

### `api/` — 契约层

- `I<Module>Project`：UI 可调用的命令接口
- `I<Module>ProjectListener`：Logic 向 UI 推送的事件
- 请求/响应 DTO（若需跨层传递）

## 标准协作模式

### 1. Project（Logic 门面）

Logic 实现类（如 `AlbumProject`）实现 `api` 中的 `I*Project`：

- 接收 UI 发起的**命令**（`loadAlbum`、`toggleSelect`）
- 在后台执行 IO/计算
- 完成后通过 `ListenerManager` 通知 Listener

### 2. Listener（Logic → UI 事件）

UI 实现 `I*ProjectListener`，在回调中：

1. 将 Logic 模型转为 UI 模型
2. 更新 Adapter / ViewController
3. 处理纯展示逻辑（滚动位置、Toast 文案等）

```java
// UI 层：监听 + 转换 + 刷新视图
@Override
public void onAlbumLoaded(@NonNull AlbumLoaderResult result) {
  List<AlbumItemUIModel> items = new LinkedList<>();
  for (AlbumMediaItem item : result.mMediaList) {
    items.add(new AlbumItemUIModel(item.mId, item.mType, "No. " + item.mPosition, item.mPath));
  }
  mCommonAdapter.getPageList().setItems(pageNo, items);
}
```

### 3. ViewController（可选）

当 Activity/Fragment 过重时，把列表/编辑器 UI 抽到 `ui/` 下的 ViewController（如 `TodoListViewController`）：

- 持有 `RecyclerView`、Adapter、ViewHolder
- 通过 `I*Project` 接口响应用户操作
- **不**包含业务规则（过滤、持久化、校验逻辑仍在 Logic）

### 4. 依赖注入 / 获取 Project

UI 通过窄接口获取 Project 实例，避免直接 `new AlbumProject()` 散落在多处：

- Activity 实现 `IServiceProvider`，Fragment 向上转型获取
- 或由模块 `*API.createProject()` 在壳层统一创建

## AI 开发检查清单

实现或修改功能前，逐项确认：

1. **新类归属**：先问「这是展示还是业务？」再选 `ui/` 或 `logic/`
2. **import 方向**：Logic 文件中没有 `ui`、`view`、`fragment`、`activity`、`widget` 包
3. **UI 不碰实现**：UI 只依赖 `api` 接口，不 import `logic.AlbumProject` 等实现类
4. **模型分离**：列表项若需 `layoutId`/格式化字符串，建 `*UIModel`，不污染 Logic 模型
5. **回调薄、转换在 UI**：Listener 里做 DTO→UIModel；业务判断留在 Logic
6. **异步出口在 Logic**：`subscribeOn(Schedulers.io())` 等调度写在 Logic；UI 只在主线程回调里更新视图
7. **生命周期**：UI 在 `onDestroy`/`onDestroyView` 移除 Listener，Logic 提供 `close()` 释放资源

## 反模式（不要做）

| 反模式 | 正确做法 |
| --- | --- |
| 在 Fragment 里写 SQL/网络/复杂业务判断 | 移到 `logic/`，Fragment 只调 `IProject` 方法 |
| Logic 类 import `R.layout` 或操作 View | Logic 返回数据，UI 决定如何展示 |
| UI 直接 `new XxxProject()` 并调用内部方法 | 依赖 `IXxxProject` 接口 |
| 在 ViewModel/Presenter 里持有 View 引用 | 用 Listener/观察者，UI 拉取更新 |
| 共用一个大 Model 同时服务 UI 和持久化 | 拆成 Logic Model + UI Model |

## Lint 规则（xframelint）

本仓库 `xframelint` 模块用 Android Lint 自动检查分层。编写代码时应满足：

| Issue ID | 规则 | 检测方式 |
| --- | --- | --- |
| `DoNotUseViewInLogic` | Logic 不得引用 UI | 包名含 `.logic` 的文件不得 import 含 `.ui`/`.view`/`.fragment`/`.activity`/`.widget` 的类，以及 `android.view.*` |

### 在其他 Android 项目中安装 Lint

外部项目应使用 **`lintChecks`** 接入（不要用 `compileOnly` / `implementation`）。完整步骤见 [install-lint.md](references/install-lint.md)。

**最快方式（JitPack）：**

```gradle
// 项目 repositories 中添加
maven { url 'https://jitpack.io' }

// app 及每个 library 模块的 dependencies 中添加
lintChecks 'com.github.fengshihao.XFrame:xframe_lint_aar:1.0.0'
```

**或使用本仓库一键脚本：**

```gradle
apply from: rootProject.file('gradle/xframe-lint-install.gradle')
```

**本地 composite build：**

```gradle
lintChecks project(':xframe_lint_aar')
```

安装后运行 `./gradlew lint` 验证；Logic 中错误 import UI 类会报 `DoNotUseViewInLogic`。

> **AI 提示**：为用户的 Android 项目接入分层检查时，优先添加 JitPack `lintChecks` 依赖；若用户 fork 了 XFrame 或需自定义包名规则，改用 submodule + `lintChecks project(...)` 或本地 JAR。

运行测试验证 lint：

```bash
./gradlew :xframelint:test
```

编写新规则时可参考 `xframelint/src/main/java/com/fengshihao/xframe/lint/Utils.java` 中的路径匹配逻辑。

**待完善规则**（README 已规划，实现可参考）：

- UI 不得 import `logic` 包（仅允许 `logic.model` 与 `api`）
- `api` 包内容类型限制（仅 interface / 数据类 / final 工具类）

## 跨平台泛化

理念不限于 Android，可映射到其他客户端：

| 概念 | Android (XFrame) | Web / 其他 |
| --- | --- | --- |
| UI 层 | `ui/` Activity/Fragment/View | `components/`、`views/` |
| Logic 层 | `logic/` Project/Repository | `domain/`、`services/`、`store/` |
| 契约层 | `api/` interface + Listener | `types/`、`ports/`、action/event 类型 |
| 推送更新 | Listener 回调 | 订阅 store / event bus / observable |
| 拉取展示 | UIModel 转换 | ViewModel / selector / 格式化函数 |

核心不变：**展示层依赖抽象，业务层不依赖展示层**。

## 本仓库参考实现

| 场景 | 参考文件 |
| --- | --- |
| 完整模块分层 | `album/src/main/java/com/fengshihao/album/` |
| Logic Project + 异步加载 | `album/.../logic/AlbumProject.java` |
| UI Fragment + Listener | `album/.../ui/AlbumFragment.java` |
| ViewHolder 只调接口 | `album/.../ui/AlbumMediaViewHolder.java` |
| Logic/UI 模型分离 | `logic/model/AlbumMediaItem.java` ↔ `ui/AlbumItemUIModel.java` |
| ViewController 模式 | `app/.../ui/todolist/TodoListViewController.java` |
| 简单 Todo 全流程 | `app/.../logic/todolist/` + `app/.../ui/todolist/` |
| Listener 基础设施 | `xframe/.../logic/listener/ListenerManager.java` |
| Lint 检测器 | `xframelint/.../lint/XFrameLint.java` |

## 交付标准

完成开发后，确认：

1. 新代码落在正确的 `ui/` / `logic/` / `api/` 包下
2. 依赖方向正确，无反向 import
3. UI 通过 interface 与 Logic 通信，Listener 生命周期已处理
4. `./gradlew :xframelint:test` 通过（若改动涉及分层边界）
5. 外部项目已按 [install-lint.md](references/install-lint.md) 接入 `lintChecks` 并能跑通 `./gradlew lint`
