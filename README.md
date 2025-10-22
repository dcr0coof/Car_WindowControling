# 模块化新能源车窗控制系统

## 项目目标与核心功能

本项目的目标是创建一个模拟的、模块化的智能车窗控制系统。它旨在通过软件模拟现代汽车中车窗的各种控制逻辑和功能，重点体现模块化设计、安全特性以及未来可扩展性。

核心功能包括：

1.  **基本车窗操作**：
    *   打开/关闭：允许用户以指定速度控制车窗的开启和关闭。
    *   停止：可以随时停止车窗的移动。
    *   位置控制：车窗可以移动到全开、全关或部分打开的状态。

2.  **电源管理**：
    *   模拟车窗系统的不同电源状态（如：`ON`, `OFF`, `STANDBY`）。
    *   车窗操作会受电源状态限制。

3.  **安全特性**：
    *   紧急停止：提供一个可以立即停止所有车窗动作的机制。
    *   障碍物检测（模拟）：通过模拟的力度和距离感应来判断是否有障碍物，并自动停止车窗移动。
    *   安全条件检查：在执行开关窗操作前，会检查是否存在安全隐患。

4.  **位置权限管理（驾驶员特权）**：
    *   系统区分不同的车窗位置（驾驶位、副驾驶、后排左、后排右）。
    *   驾驶员车窗控制器拥有锁定/解锁其他乘客车窗的权限。
    *   每个车窗也支持用户"自锁"。

5.  **状态监控与反馈**：
    *   系统能够查询每个车窗的详细状态（高度、移动、方向、锁定、功耗等）。
    *   状态通过日志和UI界面进行反馈。

6.  **模块化设计**：
    *   **模型 (Model)**: 定义核心数据结构和枚举（如 `WindowState`, `WindowStatus` 等）。
    *   **执行器 (Actuator)**: `WindowActuator` 类模拟物理车窗的运动和感知。
    *   **控制器 (Controller)**: `WindowController` 类是核心逻辑单元，处理用户请求、安全检查、电源和锁定管理等。
    *   **用户界面 (UI)**: `WindowControlApp` 和 `WindowControlPanel` 提供图形化界面。

## 技术栈与工具

*   **语言**: Java (JDK 11 编译, JDK 14+ 运行 `jpackage`)
*   **构建工具**: Apache Maven
*   **UI框架**: JavaFX (通过 `openjfx` 依赖)
*   **核心库**:
    *   Lombok: 简化Java代码。
    *   SLF4J + Logback: 日志记录。
*   **打包工具**:
    *   `maven-shade-plugin`: 创建 uber-JAR。
    *   `jpackage`: 创建平台特定的原生应用安装包/镜像。

## 项目结构 (Java - Maven)

```
├── pom.xml                 # Maven 配置文件
├── README.md               # 项目说明文件
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/smartcar/window/
│   │   │       ├── model/      # 数据模型 (Enums, POJOs)
│   │   │       ├── actuator/   # 车窗物理执行器
│   │   │       ├── controller/ # 核心业务逻辑控制器
│   │   │       └── ui/         # JavaFX 用户界面
│   │   │           ├── WindowControlApp.java
│   │   │           └── WindowControlPanel.java
│   │   └── resources/        # 资源文件 (如logback.xml, 未来可放图标等)
│   └── test/
│       └── java/             # 单元测试
└── target/                   # 构建输出目录
    ├── classes/              # 编译后的 .class 文件
    ├── jpackage-input/       # uber-JAR 供 jpackage 使用
    ├── window-control-system-1.0-SNAPSHOT.jar  # Uber-JAR
    └── window-control-system.app # (macOS) 打包后的原生应用
                                # (或 window-control-system/ 文件夹内含 .exe (Windows))
```

## 如何编译和运行

### 前提条件

*   安装 Java Development Kit (JDK) 11 或更高版本 (推荐 JDK 14+ 以使用 `jpackage`)。
*   安装 Apache Maven。
*   确保 JDK 和 Maven 的 `bin` 目录已添加到系统 PATH 环境变量中。

### 编译项目

在项目根目录下打开终端或命令行，运行：
```bash
mvn clean compile
```

### 运行UI应用 (通过 Maven JavaFX Plugin)

编译成功后，可以通过 Maven JavaFX 插件直接运行UI：
```bash
mvn javafx:run
```

### 运行 Uber-JAR (如果已打包)

如果已经执行过 `mvn package` (见下一节)，会在 `target/` 目录下生成一个 uber-JAR (例如 `window-control-system-1.0-SNAPSHOT.jar`)。
你可以直接运行这个JAR文件 (需要Java环境，且JavaFX模块在类路径中，uber-JAR已包含它们)：
```bash
java -jar target/window-control-system-1.0-SNAPSHOT.jar
```

## 如何打包原生应用

本项目配置了使用 `jpackage` 工具将应用打包成平台特定的原生应用（macOS 为 `.app`，Windows 为 `.exe` 及相关文件）。

在项目根目录下运行：
```bash
mvn clean package
```

这条命令会：
1.  清理旧的构建产物。
2.  编译代码。
3.  使用 `maven-shade-plugin` 创建一个包含所有依赖的 "uber-JAR"。
4.  将此 uber-JAR 复制到 `target/jpackage-input/` 目录。
5.  根据当前操作系统激活对应的 Maven profile (`mac-package` 或 `windows-package`)。
6.  调用 `jpackage` 工具，使用 `target/jpackage-input/` 中的 uber-JAR 和本地 Maven 仓库中的 JavaFX 模块来创建原生应用。

**产物位置**：
*   **macOS**: 在 `target/` 目录下会生成 `window-control-system.app`。
*   **Windows**: 在 `target/` 目录下会生成一个名为 `window-control-system` 的文件夹，其中包含 `.exe` 启动器和所需的运行时文件。

**重要注意事项**：
*   **JDK 版本**: `jpackage` 是 JDK 14 及以上版本提供的工具。执行打包的机器必须安装 JDK 14+，并且 `jpackage` 命令在其 PATH 中。
*   **JavaFX 模块路径**: `pom.xml` 中的 `jpackage` 配置通过 `--module-path` 参数指向了本地 Maven 仓库 (`~/.m2/repository/org/openjfx/...`) 中的 JavaFX JAR 文件。这使得 `jpackage` (内部的 `jlink`) 能够找到所需的 JavaFX 模块。
*   **平台特定构建**: 要构建 macOS 应用，需在 macOS上运行 `mvn clean package`。要构建 Windows 应用，需在 Windows 上运行该命令。
*   **应用图标**: `pom.xml` 中为 `jpackage` 配置预留了添加应用图标的参数（已注释）。您可以取消注释并提供 `.icns` (macOS) 或 `.ico` (Windows) 图标文件的路径来定制应用图标。

## 未来可扩展方向

*   **完善UI**: 增加更多视觉反馈，如动画模拟车窗升降。
*   **更精细的障碍物检测逻辑**: 例如，区分软硬障碍物，遇阻后轻微回退。
*   **网络通信/远程控制**: 模拟通过车载网络或手机App远程控制车窗。
*   **配置文件**: 将固定参数外部化到配置文件中。
*   **单元测试**: 为各个模块编写更全面的单元测试。
*   **其他安全特性**: 如儿童锁，速度相关的自动升窗等。

---
感谢您的使用！ 