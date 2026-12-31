[README.md](https://github.com/user-attachments/files/37048660/README.md)
# RN密码管理（RN1）

一款面向 Android 的本地密码管理应用：通过**双种子确定性算法**生成密码，并把账号密码保存在**按账户隔离、AES-256 加密的本地密码库**中。全部数据仅存放在设备本地，不联网、不上传。

> 应用名称：RN密码管理　｜　包名：`com.lte.rn1`　｜　作者：LTE

## 功能特性

### 密码生成器
- 输入两个种子（A / B）与目标长度（1 ~ 64），得到**确定性**密码：同一种子与长度每次生成结果相同，无需记忆密码本身。
- 支持三种输出类型（全字符 / 数字字母 / 纯数字）与两种输入类型（数字 / 字符），以及生成方法切换。
- 生成结果一键复制，支持清空剪贴板、随机填充种子；旧版输出略超目标长度时可一键截取前 N 位。
- **向后兼容**：旧版能正常生成的密码逐字符保持不变；仅修复旧版会报错的输入路径，并保证修复分支输出全部为可打印 ASCII，不含乱码或控制字符。

### 密码库
- 三级结构：**项目 → 账户 → 密码**，支持逐层进入与面包屑导航。
- 点击密码立即复制并弹出提示；支持密码掩码显示 / 明文切换。
- 编辑模式：新增、改名、删除（含二次确认）；长按进入多选，可批量删除。
- 密码库以 **ZIP + AES-256** 加密存储在应用私有目录，每次进入临时解压到缓存，退出时若有修改自动重新加密写回。
- 保存采用「先写临时包再原子替换」策略，失败时保留旧包与本地缓存，避免丢失唯一密码库。
- 兼容从旧版 `/storage/emulated/0/.pr/` 位置的密码库读取，并可选择同步更新旧包。

### 账户与安全
- 支持多账户：账户密码使用 **BCrypt（强度 12）** 加盐哈希存储，登录后用于解压对应账户的密码库。
- 账户切换时自动回存未保存的旧账户修改，避免跨账户串数据。
- 修改登录密码时同步重打包密码库压缩包；任一步失败自动回滚，避免账号与密码库密码不一致导致数据打不开。
- 删除账户会一并清理其登录信息与本地密码库文件（操作前有风险提示与二次确认）。

### 界面
- 基于 Material 3 风格重构，支持 **DayNight 深色 / 浅色主题**，统一卡片、圆角按钮与矢量图标。

## 技术栈

| 类别 | 说明 |
| --- | --- |
| 语言 | Java 17（纯 Java，无 Kotlin） |
| 构建 | Gradle 8.2 + Android Gradle Plugin 8.2.2 |
| 最低 / 目标 SDK | minSdk 26（Android 8.0）/ targetSdk 34（Android 14） |
| UI | AppCompat、Material Components、ConstraintLayout、ViewBinding |
| 加密与压缩 | `at.favre.lib:bcrypt:0.10.2`（账户密码哈希）、`net.lingala.zip4j:zip4j:2.11.5`（ZIP AES-256） |
| 版本管理 | Gradle Version Catalog（`gradle/libs.versions.toml`） |

## 项目结构

```
app/src/main/
├── java/
│   ├── com/lte/rn1/
│   │   ├── MainActivity.java        # 首页：登录弹窗、功能入口、关于
│   │   ├── shengChengActivity.java  # 密码生成页 + 全局复制/弹窗工具
│   │   ├── keyStoreActivity.java    # 密码库浏览、编辑、多选删除、保存
│   │   ├── settingActivity0.java    # 设置：账户管理、改密、删除账户
│   │   ├── Config.java              # 配置与账户哈希/工具方法
│   │   ├── generate.java            # 双种子确定性密码生成算法
│   │   └── LoginActivity.java       # 预留页面
│   └── tool/
│       ├── login.java               # 登录弹窗、账户校验与切换保护
│       ├── Ziptool.java             # 密码库 ZIP 加解压、权限与缓存归属
│       ├── leadDataP.java           # 密码库文本数据格式读写
│       ├── FileTool.java            # 文件与目录工具
│       └── loginDialogListener.java # 登录回调接口
└── res/
    ├── layout/                      # 各页面与弹窗布局
    ├── drawable/                    # 卡片背景、按钮背景、矢量图标
    ├── values/ & values-night/      # 双主题配色与样式
    └── values/strings.xml           # 文案资源
```

## 数据存储说明

所有数据位于应用私有目录（`getExternalFilesDir`，不可用时回退 `getFilesDir`）：

```
<app-private>/
├── config                     # 8 字节应用配置
├── last_user                  # 上次登录用户名
└── user/<用户名>/
    └── password               # BCrypt 登录密码哈希
```

密码库加密压缩包命名为 `#<用户名><MM-dd>.zip`，存放在应用专属的密码库目录；缓存目录仅存当前会话临时解压的内容，退出密码库时清理。

### 密码库文本格式

由 `leadDataP` 维护的层级文本格式：

- 项目行以 `|` 开头、以 `:` 结尾，内容紧跟制表符 `\t`
- 账户（用户）行以 `-` 开头
- 密码行以 `>` 开头

读取端对缺失 `:` 的旧文件以换行符兜底；项目名称不允许包含英文冒号。

## 构建与运行

### 环境要求

- JDK 17（AGP 8.2.2 需要 JDK 17；请勿使用 JDK 21+，可能不兼容）
- Android SDK Platform 34
- Gradle 由 Wrapper 自动下载（`gradle-wrapper.properties`）

### 编译 Debug 包

```bash
# Windows
gradlew.bat assembleDebug

# macOS / Linux
./gradlew assembleDebug
```

若本机默认 JDK 与项目不匹配，可通过 Gradle 属性指定 JDK 17 路径：

```bash
# Windows（PowerShell 中 -D 参数需加双引号）
.\gradlew.bat assembleDebug "-Dorg.gradle.java.home=D:\path\to\jdk17"

# macOS / Linux
./gradlew assembleDebug -Dorg.gradle.java.home=/path/to/jdk17
```

依赖已缓存时可追加 `--offline` 离线构建：

```bash
./gradlew assembleDebug --offline
```

生成产物位于 `app/build/outputs/apk/debug/`。

### 依赖仓库

`settings.gradle` 统一配置了 `google()`、`mavenCentral()` 以及阿里云镜像，国内网络环境下可加速依赖下载。

## 权限说明

- `MANAGE_EXTERNAL_STORAGE`：**仅用于兼容访问旧版公共目录 `/storage/emulated/0/.pr/` 的密码库**；使用应用私有目录时不依赖该权限。
- 应用不申请网络权限，无任何联网行为。

## 注意事项

- 密码由种子确定性派生，请务必牢记种子与长度；**忘记账户登录密码将无法恢复密码库内容**。
- 首次从旧版迁移时，若登录密码与密码库压缩包密码不一致会提示失败，请先确保两者一致。
- 修改密码生成算法时必须保持向后兼容：旧版能正常生成的结果必须逐字符不变，仅可修复报错路径与受限长度范围。
