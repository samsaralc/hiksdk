# HikSDK - 海康威视 Go SDK

[![Go Version](https://img.shields.io/badge/Go-%3E%3D%201.25-blue)](https://golang.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> 🎥 海康威视设备的 Go 语言封装，覆盖登录、设备信息、PTZ 云台控制、视频预览、报警监听等常用功能。

## 📖 简介

HikSDK 是海康威视官方 C SDK 的 Go 语言封装，通过 CGO 调用底层 SDK，提供简洁易用的 Go API。支持网络摄像机（IPC）、网络视频录像机（NVR）、数字视频录像机（DVR）等全系列海康设备。

## ✨ 功能特性

- ✅ **用户认证**：设备登录/登出（V30/V40）、动态IP解析
- ✅ **PTZ 控制**：统一控制器设计，支持云台移动、相机控制、辅助设备，提供自动/手动两种控制模式
- ✅ **报警监听**：报警事件监听和处理
- ✅ **错误处理**：统一的 `HKError` 结构体，包含240+错误码和详细说明
- ✅ **跨平台支持**：完美兼容 Windows/Linux amd64
- ✅ **模块化设计**：独立子包（auth/ptz/alarm），职责单一，易于扩展

## 🌍 跨平台兼容性

本项目已完美适配 **Windows** 和 **Linux** 平台，经过深度优化，确保最佳性能和稳定性：

### 平台支持
- ✅ **Windows x64**：使用 MinGW-w64 编译，支持 Windows 10/11
- ✅ **Linux x64**：使用 GCC 编译，支持主流发行版（Ubuntu、Debian、CentOS、Arch等）
- ✅ **自动平台检测**：通过 CGO 构建标签自动选择正确的库和类型定义
- ✅ **类型兼容性**：完整处理所有 Windows/Linux 类型差异（HWND、句柄类型、调用约定等）

### 技术特性
- 🔧 **智能链接顺序**：优化了库链接顺序，确保依赖关系正确
- 🧵 **线程安全**：使用互斥锁和生命周期标记管理 SDK 的初始化与清理，可在 `Cleanup()` 后安全重新初始化
- 📦 **资源管理**：使用 `cgo.Handle` 正确管理 Go 与 C 之间的资源传递
- 🎯 **零拷贝优化**：在回调函数中使用零拷贝技术提高性能
- 🛡️ **安全边界检查**：所有 C 字符串操作都有边界检查，防止缓冲区溢出

> 💡 **技术说明**：本项目使用 CGO 调用海康 C SDK，采用了多项跨平台最佳实践，确保代码在不同平台上的一致性和可靠性。

## 📥 安装配置

### 前置要求：CGO 环境准备

本项目使用 CGO 调用海康 C SDK，因此需要确保 CGO 已启用并安装 C 编译器。

#### 1. 启用 CGO

CGO 在 Go 中默认是启用的。如果之前手动禁用过，需要重新启用：

```bash
# Linux / macOS
export CGO_ENABLED=1

# Windows PowerShell
$env:CGO_ENABLED=1
```

**永久启用（推荐）：**

- **Linux / macOS**：添加到 `~/.bashrc` 或 `~/.zshrc`
  ```bash
  echo 'export CGO_ENABLED=1' >> ~/.bashrc
  source ~/.bashrc
  ```

- **Windows**：在系统环境变量中添加 `CGO_ENABLED=1`

#### 2. 安装 C 编译器

##### Windows

需要安装 **MinGW-w64**（GCC for Windows）：

**方式一：使用 MSYS2（推荐）**

1. 下载并安装 [MSYS2](https://www.msys2.org/)
2. 打开 MSYS2 终端，执行：
   ```bash
   pacman -S mingw-w64-x86_64-gcc
   ```
3. 将 MinGW bin 目录添加到系统 PATH（通常是 `C:\msys64\mingw64\bin`）

**方式二：独立安装包**

1. 从 [MinGW-w64 下载页面](https://github.com/niXman/mingw-builds-binaries/releases) 下载最新版本
2. 解压到目录，如 `C:\mingw64`
3. 将 `C:\mingw64\bin` 添加到系统 PATH

**验证安装：**
```bash
gcc --version
```

##### Linux

安装 GCC 编译器：

**Ubuntu / Debian：**
```bash
sudo apt-get update
sudo apt-get install -y build-essential gcc
```

**CentOS / RHEL / Fedora：**
```bash
sudo yum groupinstall "Development Tools"
sudo yum install gcc
```

**Arch Linux：**
```bash
sudo pacman -S base-devel gcc
```

**验证安装：**
```bash
gcc --version
```

##### macOS

安装 Xcode Command Line Tools：

```bash
xcode-select --install
```

**验证安装：**
```bash
gcc --version
```

---

### 步骤 1：安装 SDK

```bash
go get github.com/samsaralc/hiksdk
```

### 步骤 2：下载并配置海康 SDK 动态库

由于使用了 CGO，需要让系统能找到海康 SDK 的动态库。**请从海康官网下载 SDK 并配置到系统路径。**

#### 2.1 下载海康 SDK

1. **访问海康威视开放平台下载页面**：
   - 下载地址：https://open.hikvision.com/download/5cda567cf47ae80dd41a54b3?type=10
   - 需要注册/登录海康开放平台账号

2. **选择对应平台的 SDK**：
   - **Windows**：下载 Windows 版本的 SDK（包含 `.dll` 文件）
   - **Linux**：下载 Linux 版本的 SDK（包含 `.so` 文件）

3. **解压 SDK 包**：
   - 解压到本地目录，例如：
     - Windows: `C:\HikSDK\`
     - Linux: `~/HikSDK/` 或 `/opt/HikSDK/`

#### 2.2 配置系统路径

##### Windows

**方式一：通过系统环境变量配置（推荐）**

1. 找到 SDK 解压后的库文件目录（通常包含 `HCNetSDK.dll` 等文件）
2. 复制该目录路径，例如：`C:\HikSDK\lib`
3. 添加到系统 PATH：
   - 右键"此电脑" → "属性" → "高级系统设置" → "环境变量"
   - 在"系统变量"中找到 `Path`，点击"编辑"
   - 点击"新建"，粘贴库文件目录路径
   - 点击"确定"保存
4. **重新打开终端**使配置生效

**方式二：通过 PowerShell 配置（管理员权限）**

```powershell
# 替换为你的 SDK 库文件实际路径
$sdkLibPath = "C:\HikSDK\lib"

# 读取当前用户 PATH
$currentPath = [Environment]::GetEnvironmentVariable("Path", "User")

# 检查是否已存在
if ($currentPath -notlike "*$sdkLibPath*") {
    $newPath = "$currentPath;$sdkLibPath"
    [Environment]::SetEnvironmentVariable("Path", $newPath, "User")
    Write-Host "✓ 已添加到 PATH: $sdkLibPath" -ForegroundColor Green
    Write-Host "⚠ 请重新打开终端后生效" -ForegroundColor Yellow
} else {
    Write-Host "✔ 路径已存在: $sdkLibPath" -ForegroundColor Green
}
```

##### Linux / macOS

**方式一：通过 LD_LIBRARY_PATH 配置（推荐）**

1. 找到 SDK 解压后的库文件目录（通常包含 `libhcnetsdk.so` 等文件）
2. 编辑 `~/.bashrc`（或 `~/.zshrc`）：

```bash
# 替换为你的 SDK 库文件实际路径
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/HikSDK/lib
```

3. 使配置生效：

```bash
source ~/.bashrc  # 或 source ~/.zshrc
```

**方式二：复制到系统库目录（需要 root 权限）**

```bash
# 将 SDK 库文件复制到系统库目录
sudo cp /path/to/HikSDK/lib/*.so /usr/local/lib/

# 更新动态链接库缓存
sudo ldconfig
```

**方式三：通过脚本自动配置**

```bash
#!/bin/bash

# 替换为你的 SDK 库文件实际路径
HIKSDK_LIB="/opt/HikSDK/lib"

# 检查目录是否存在
if [ ! -d "$HIKSDK_LIB" ]; then
    echo "✗ 目录不存在: $HIKSDK_LIB"
    echo "  请先下载并解压海康 SDK"
    exit 1
fi

# 备份配置文件
SHELL_RC=~/.bashrc
if [ -f ~/.zshrc ]; then
    SHELL_RC=~/.zshrc
fi

BACKUP_FILE="${SHELL_RC}.bak-hiksdk"
if [ ! -f "$BACKUP_FILE" ]; then
    cp "$SHELL_RC" "$BACKUP_FILE"
    echo "✓ 已备份配置文件"
fi

# 删除旧配置
sed -i '/HikSDK\|hiksdk/d' "$SHELL_RC"

# 添加新配置
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:$HIKSDK_LIB" >> "$SHELL_RC"
echo "✓ 已更新配置文件: $SHELL_RC"

# 立即生效
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$HIKSDK_LIB"
echo "✓ 已即时生效: $HIKSDK_LIB"
echo "⚠ 请重新打开终端或执行: source $SHELL_RC"
```

> 💡 **提示**：
> - SDK 库文件路径请根据实际解压位置修改
> - 配置完成后需要**重新打开终端**才能生效
> - 如果使用 zsh，将 `~/.bashrc` 改为 `~/.zshrc`

### 步骤 3：验证配置 ✅

重启终端，然后运行：

```bash
# 克隆本项目测试（或直接在你的项目中使用）
git clone https://github.com/samsaralc/hiksdk.git
cd hiksdk/examples

# 修改 login_test.go 中的 IP、用户名、密码
# 然后运行测试
go test -v -run TestLoginMethods
```

**如果能看到测试通过，配置成功！** 🎉

> 💡 **说明**：SDK 库路径配置是一次性的，配置完成后，之后在任何项目中使用本 Go SDK 都无需再次配置。

## 🔧 系统要求

- **Go 版本**：1.25 或更高版本
- **操作系统**：Windows 或 Linux（支持 amd64 架构）
- **CGO 支持**：必须启用 CGO（`CGO_ENABLED=1`）
- **C 编译器**：
  - Windows：MinGW-w64 (gcc)
  - Linux：gcc（通过 build-essential 或 Development Tools 安装）
  - macOS：Xcode Command Line Tools
- **硬件**：海康威视网络设备（IPC、NVR、DVR 等）
- **网络**：设备需要在网络可达范围内

> 💡 **重要提示**：由于本项目使用 CGO 调用海康 C SDK，必须确保已安装 C 编译器并启用 CGO。详见 [安装配置](#-安装配置) 部分。

## 🚀 快速开始

> 💡 **提示**：完成上方"安装配置"两步后，就可以在任何地方直接使用了！

### 1. 基础使用

#### 最简示例（v2.0+ 推荐方式）

```go
package main

import (
	"fmt"
	"github.com/samsaralc/hiksdk/core/auth"
)

func main() {
	// 创建设备连接凭据
	cred := &auth.Credentials{
		IP:       "192.168.1.64",
		Port:     8000,
		Username: "admin",
		Password: "password",
	}

	// 登录设备（推荐使用V40版本）
	session, err := auth.LoginV40(cred)
	if err != nil {
		fmt.Printf("登录失败: %v\n", err)
		// 输出: 登录设备(V40)失败，错误码: 1, 用户名或密码错误
		return
	}
	defer auth.Logout(session.LoginID)
	defer auth.Cleanup()
	
	fmt.Printf("登录成功！\n")
	fmt.Printf("  登录ID: %d\n", session.LoginID)
	fmt.Printf("  设备序列号: %s\n", session.SerialNumber)
	fmt.Printf("  通道数量: %d\n", session.ChannelNum)
}
```

> ✨ **设计说明**:
> - SDK 会在第一次调用登录时自动初始化
> - 使用 `auth.LoginV40(cred)` 返回会话信息
> - 内部使用互斥锁和状态标记保证初始化/清理的线程安全
> - 程序结束前调用 `auth.Cleanup()` 清理资源

#### PTZ控制示例（v2.0+ 统一控制器）

```go
package main

import (
	"fmt"
	"time"
	"github.com/samsaralc/hiksdk/core/auth"
	"github.com/samsaralc/hiksdk/core/ptz"
)

func main() {
	// 1. 初始化SDK
	err := auth.InitSDK(0, 0, 0, true)
	if err != nil {
		fmt.Printf("SDK初始化失败: %v\n", err)
		return
	}
	defer auth.Cleanup()

	// 2. 登录设备
	cred := &auth.Credentials{
		IP:       "192.168.1.64",
		Port:     8000,
		Username: "admin",
		Password: "password",
	}
	
	session, err := auth.LoginV40(cred)
	if err != nil {
		fmt.Printf("登录失败: %v\n", err)
		return
	}
	defer auth.Logout(session.LoginID)
	
	fmt.Printf("✓ 登录成功 (ID: %d)\n", session.LoginID)

	// 3. 创建统一的PTZ控制器
	ctrl := ptz.NewController(session.LoginID, 1)  // 通道1

	// 4. 云台移动（自动控制时长）
	fmt.Println("\n云台移动控制:")
	ctrl.Right(5, 2*time.Second)  // 右转2秒
	ctrl.Up(5, 2*time.Second)     // 上仰2秒

	// 5. 相机控制
	fmt.Println("\n相机控制:")
	ctrl.ZoomIn(1*time.Second)    // 焦距放大1秒
	
	// 6. 辅助设备
	fmt.Println("\n辅助设备:")
	ctrl.LightOn()                // 开启灯光
	time.Sleep(2*time.Second)
	ctrl.LightOff()               // 关闭灯光

	// 7. 手动控制（灵活模式）
	fmt.Println("\n手动控制:")
	ctrl.StartLeft(4)             // 开始左转
	time.Sleep(3*time.Second)     // 自己控制时长
	ctrl.StopLeft()               // 停止左转
	
	fmt.Println("\n✓ 所有操作完成！")
}
```

### 2. PTZ 云台控制

#### 统一的PTZ控制器

```go
import (
	"time"
	"github.com/samsaralc/hiksdk/core"
	"github.com/samsaralc/hiksdk/core/ptz"
)

// 创建统一的PTZ控制器（云台、相机、辅助设备）
ctrl := ptz.NewController(dev.GetLoginID(), 1)

// ===== 方式1：自动控制时长（简单） =====
// 云台移动
ctrl.Right(5, 2*time.Second)     // 右转2秒，速度5
ctrl.Up(7, 2*time.Second)        // 上仰2秒，速度7
ctrl.UpRight(5, 3*time.Second)   // 右上斜向移动3秒

// 相机控制
ctrl.ZoomIn(1 * time.Second)     // 焦距放大（拉近）1秒
ctrl.ZoomOut(1 * time.Second)    // 焦距缩小（拉远）1秒
ctrl.FocusNear(1 * time.Second)  // 焦点前调（聚焦近处）1秒
ctrl.IrisOpen(1 * time.Second)   // 光圈扩大（变亮）1秒

// ===== 方式2：手动开始/停止（灵活） =====
// 开始右转
ctrl.StartRight(5)               // 速度5
time.Sleep(3 * time.Second)      // 自己控制时长
ctrl.StopRight()                 // 停止

// 开始焦距放大
ctrl.StartZoomIn()
time.Sleep(500 * time.Millisecond)
ctrl.StopZoomIn()

// 自动扫描
ctrl.AutoScan(3)                 // 开始扫描，速度3
time.Sleep(10 * time.Second)     // 扫描10秒
ctrl.StopAutoScan()              // 停止扫描
```

#### 预置点控制

```go
// 创建预置点管理器
preset := ptz.NewPresetManager(dev.GetLoginID(), 1)

// 设置预置点1（原点）
preset.SetPreset(1)

// 移动到其他位置
ctrl := ptz.NewController(dev.GetLoginID(), 1)
ctrl.Left(4, 3*time.Second)

// 转到预置点1（回到原点）
preset.GotoPreset(1)

// 删除预置点1
preset.DeletePreset(1)
```

#### 巡航控制

```go
// 创建巡航管理器
cruise := ptz.NewCruiseManager(dev.GetLoginID(), 1)

// 配置巡航路径1
cruise.AddPresetToCruise(1, 1, 10)    // 路径1点1->预置点10
cruise.AddPresetToCruise(1, 2, 20)    // 路径1点2->预置点20
cruise.SetCruiseDwellTime(1, 1, 5)    // 点1停顿5秒
cruise.SetCruiseSpeed(1, 1, 20)       // 点1速度20

// 开始巡航
cruise.StartCruise(1)

// 停止巡航
cruise.StopCruise(1)
```

#### 轨迹控制

```go
// 创建轨迹管理器
track := ptz.NewTrackManager(dev.GetLoginID(), 1)

// 开始记录轨迹
track.StartRecordTrack()

// 手动控制云台移动（会被记录）
ctrl := ptz.NewController(dev.GetLoginID(), 1)
ctrl.Right(5, 2*time.Second)
ctrl.Up(5, 2*time.Second)

// 停止记录
track.StopRecordTrack()

// 执行记录的轨迹
track.RunTrack()
```

### 3. 报警监听

```go
// 设置报警回调
err := dev.SetAlarmCallBack()
if err != nil {
	fmt.Printf("设置回调失败: %v\n", err)
	return
}

// 启动报警监听
err = dev.StartListenAlarmMsg()
if err != nil {
	fmt.Printf("启动监听失败: %v\n", err)
	return
}
defer dev.StopListenAlarmMsg()

// 报警事件将通过回调函数触发
// 等待报警事件...
```

## 📁 项目结构

```
hiksdk/
├── core/                      # 核心包
│   ├── errors.go             # 统一错误处理（240+错误码）
│   ├── hiksdk_wrapper.h      # CGO跨平台头文件
│   │
│   ├── auth/                 # 认证模块（✅ 用户注册.md）
│   │   └── login.go          # SDK初始化、登录/登出、动态IP解析
│   │
│   ├── alarm/                # 报警模块（✅ 监听报警.md）
│   │   └── listener.go       # 报警监听
│   │
│   ├── ptz/                  # PTZ控制模块（✅ 云台控制.md + 预置点.md + 巡航.md）
│   │   ├── control.go        # 移动/相机/辅助设备控制
│   │   ├── preset.go         # 预置点管理
│   │   ├── cruise.go         # 巡航管理
│   │   └── track.go          # 轨迹管理
│   │
│   └── utils/                # 工具模块
│       └── encoding.go       # GBK<->UTF8编码转换
│
├── examples/                  # 示例代码（6个测试文件）
│   ├── login_test.go         # 登录方式示例
│   ├── ptz_control_test.go   # PTZ基础控制（含原点回归）
│   ├── alarm_listen_test.go  # 报警监听
│   ├── cruise_track_test.go  # 巡航与轨迹
│   ├── ptz_advanced_test.go  # PTZ高级控制（手动控制）
│   ├── error_handling_test.go # 错误处理示例
│   └── README.md             # 示例说明文档
│
├── docs/                      # 官方文档（7个）
│   ├── 用户注册.md           # 登录接口文档
│   ├── 云台控制.md           # 云台控制文档
│   ├── 预置点.md             # 预置点文档
│   ├── 巡航.md               # 巡航与轨迹文档
│   ├── 监听报警.md           # 报警监听文档
│   ├── 获取错误信息.md       # 错误信息文档
│   └── 错误代码及说明.md     # 错误代码参考
│
├── include/                   # C SDK 头文件
├── go.mod                     # Go模块定义
├── LICENSE                    # MIT许可证
└── README.md                 # 本文件
```

## 📚 API 文档

### 核心概念

#### 两种句柄（Handle）

| 句柄类型 | 中文名 | 获取方式 | 作用域 | 用途 |
|---------|--------|---------|--------|------|
| **loginId** | 登录句柄 | `LoginV30()`/`LoginV40()` | 设备级别 | 设备配置、PTZ控制（配合通道号） |
| **lRealHandle** | 预览句柄 | `RealPlay_V40()` | 视频流级别 | 视频流控制、PTZ控制（当前预览通道） |

**详细说明：** 查看 [docs/HANDLE_EXPLANATION.md](docs/HANDLE_EXPLANATION.md)

---

### 设备管理

#### 1. 初始化与清理

```go
import "github.com/samsaralc/hiksdk/core/auth"

// 初始化SDK并设置连接参数
func main() {
	// 方式1：使用默认参数（推荐）
	err := auth.InitSDK(0, 0, 0, true)
	// 超时2秒，重试5次，重连间隔10秒，启用重连
	
	// 方式2：自定义参数
	err := auth.InitSDK(5000, 3, 15000, true)
	// 超时5秒，重试3次，重连间隔15秒，启用重连
	
	if err != nil {
		log.Fatal(err)
	}
	
	// 程序退出时清理资源
	defer auth.Cleanup()
	
	// ... 你的代码
}
```

#### 2. 设备登录

```go
import "github.com/samsaralc/hiksdk/core/auth"

// 创建连接凭据
cred := &auth.Credentials{
	IP:       "192.168.1.64",  // 设备IP
	Port:     8000,             // 端口（默认8000）
	Username: "admin",          // 用户名
	Password: "password",       // 密码
}

// 登录方式1：使用 LoginV30（兼容旧设备）
session, err := auth.LoginV30(cred)
if err != nil {
	// 处理登录失败
	fmt.Printf("登录失败: %v\n", err)
	// 输出: 登录设备(V30)失败，错误码: 1, 用户名或密码错误
}

// 登录方式2：使用 LoginV40（推荐，性能更好）
session, err := auth.LoginV40(cred)

// 会话信息
fmt.Printf("登录ID: %d\n", session.LoginID)
fmt.Printf("序列号: %s\n", session.SerialNumber)
fmt.Printf("通道数: %d\n", session.ChannelNum)

// 登出（释放连接）
err = auth.Logout(session.LoginID)
```

---

### PTZ 云台控制

#### 控制器列表

| 控制器 | 创建方式 | 主要功能 |
|--------|---------|---------|
| `Controller` | `ptz.NewController(userID, channel)` | **统一控制器**：云台移动、相机控制、辅助设备 |
| `PresetManager` | `ptz.NewPresetManager(userID, channel)` | 预置点设置/跳转/删除 |
| `CruiseManager` | `ptz.NewCruiseManager(userID, channel)` | 巡航路径配置和控制 |
| `TrackManager` | `ptz.NewTrackManager(userID, channel)` | 轨迹录制和回放 |

> 💡 **重要变更**：v2.0+ 统一使用 `Controller`，不再需要分别创建 `MovementController`、`CameraController`、`AuxiliaryController`

#### 1. 统一PTZ控制器（云台+相机+辅助设备）

```go
import "github.com/samsaralc/hiksdk/core/ptz"

// 创建统一控制器
ctrl := ptz.NewController(dev.GetLoginID(), 1)

// ===== 云台移动（两种控制方式） =====
// 方式1：自动控制时长（简单，推荐日常使用）
ctrl.Up(5, 2*time.Second)           // 上仰2秒，速度5
ctrl.Down(5, 2*time.Second)         // 下俯2秒，速度5
ctrl.Left(5, 2*time.Second)         // 左转2秒，速度5
ctrl.Right(5, 2*time.Second)        // 右转2秒，速度5
ctrl.UpLeft(4, 3*time.Second)       // 左上斜向3秒
ctrl.UpRight(4, 3*time.Second)      // 右上斜向3秒

// 方式2：手动开始/停止（灵活，用于复杂控制）
ctrl.StartRight(5)                  // 开始右转，速度5
time.Sleep(3 * time.Second)         // 自己控制时长
ctrl.StopRight()                    // 停止右转

ctrl.StartUp(7)                     // 开始上仰，速度7
// ... 执行其他操作 ...
ctrl.StopUp()                       // 停止上仰

// 自动扫描
ctrl.AutoScan(3)                    // 开始扫描，速度3
ctrl.StopAutoScan()                 // 停止扫描

// ===== 相机控制（变焦/焦点/光圈） =====
// 自动控制时长
ctrl.ZoomIn(1*time.Second)          // 焦距放大1秒
ctrl.ZoomOut(1*time.Second)         // 焦距缩小1秒
ctrl.FocusNear(1*time.Second)       // 焦点前调1秒
ctrl.FocusFar(1*time.Second)        // 焦点后调1秒
ctrl.IrisOpen(1*time.Second)        // 光圈扩大1秒
ctrl.IrisClose(1*time.Second)       // 光圈缩小1秒

// 手动开始/停止
ctrl.StartZoomIn()                  // 开始焦距放大
time.Sleep(500 * time.Millisecond)
ctrl.StopZoomIn()                   // 停止焦距放大

// ===== 辅助设备控制 =====
ctrl.LightOn()                      // 开启灯光
ctrl.LightOff()                     // 关闭灯光
ctrl.WiperOn()                      // 开启雨刷
ctrl.WiperOff()                     // 关闭雨刷
ctrl.FanOn()                        // 开启风扇
ctrl.HeaterOn()                     // 开启加热器
```

#### 3. 预置点

```go
preset := ptz.NewPresetManager(dev.GetLoginID(), 1)

preset.SetPreset(1)                 // 设置预置点1
preset.GotoPreset(1)                // 转到预置点1
preset.DeletePreset(1)              // 删除预置点1
```

#### 4. 巡航

```go
cruise := ptz.NewCruiseManager(dev.GetLoginID(), 1)

// 配置路径（路径1-32，点1-32，预置点1-255）
cruise.AddPresetToCruise(1, 1, 10)  // 路径1点1->预置点10
cruise.SetCruiseDwellTime(1, 1, 5)  // 停顿5秒
cruise.SetCruiseSpeed(1, 1, 20)     // 速度20（1-40）

// 控制
cruise.StartCruise(1)               // 开始巡航
cruise.StopCruise(1)                // 停止巡航
```

#### 5. 轨迹

```go
track := ptz.NewTrackManager(dev.GetLoginID(), 1)

track.StartRecordTrack()            // 开始记录
// ... 控制云台移动
track.StopRecordTrack()             // 停止记录
track.RunTrack()                    // 执行轨迹
```

#### 6. 辅助设备

```go
// 使用统一控制器
ctrl := ptz.NewController(dev.GetLoginID(), 1)

ctrl.LightOn()  / ctrl.LightOff()      // 灯光
ctrl.WiperOn()  / ctrl.WiperOff()      // 雨刷
ctrl.FanOn()    / ctrl.FanOff()        // 风扇
ctrl.HeaterOn() / ctrl.HeaterOff()     // 加热器
ctrl.AuxDevice1On() / ctrl.AuxDevice1Off()  // 辅助设备1
ctrl.AuxDevice2On() / ctrl.AuxDevice2Off()  // 辅助设备2
```

---

### 视频预览

#### 基本使用

```go
// 1. 创建接收器
receiver := &core.Receiver{}
err := receiver.Start()
if err != nil {
	fmt.Printf("接收器启动失败: %v\n", err)
	return
}

// 2. 启动实时预览
lRealHandle, err := dev.RealPlay_V40(channelId, receiver)
if err != nil {
	fmt.Printf("预览失败: %v\n", err)
	return
}
fmt.Printf("预览句柄: %d\n", lRealHandle)

// 3. 停止预览（重要！）
defer dev.StopRealPlay()

// 4. 接收视频数据（PS流格式）
for data := range receiver.PSMouth {
	// data 是 PS 流数据包
	fmt.Printf("收到数据包: %d bytes\n", len(data))
	
	// 你可以：
	// - 保存为文件
	// - 解析 PS 流提取 H.264/H.265
	// - 推送到流媒体服务器
	// - 进行视频分析
}
```

#### 完整的视频预览示例

```go
import (
	"fmt"
	"os"
	"os/signal"
	"syscall"
	"time"
	"github.com/samsaralc/hiksdk/core"
)

func videoPreviewExample() {
	core.InitHikSDK()
	defer core.Cleanup()

	dev := core.NewHKDevice(deviceInfo)
	dev.LoginV40()
	defer dev.Logout()

	// 启动接收器
	receiver := &core.Receiver{}
	receiver.Start()

	// 启动预览
	lRealHandle, err := dev.RealPlay_V40(1, receiver)
	if err != nil || lRealHandle < 0 {
		fmt.Printf("预览失败: %v\n", err)
		return
	}
	defer dev.StopRealPlay()

	fmt.Println("视频预览已启动，按 Ctrl+C 退出")

	// 监听退出信号
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)

	// 统计数据
	count := 0
	startTime := time.Now()

	for {
		select {
		case <-sigChan:
			fmt.Println("\n退出预览...")
			return

		case data, ok := <-receiver.PSMouth:
			if !ok {
				fmt.Println("接收通道已关闭")
				return
			}
			count++
			
			if count%100 == 0 {
				elapsed := time.Since(startTime)
				rate := float64(count) / elapsed.Seconds()
				fmt.Printf("\r已接收 %d 包 (%.2f pkt/s)    ", count, rate)
			}
		}
	}
}
```

---

### 报警监听

#### 基本使用

```go
// 1. 设置报警回调函数
err := dev.SetAlarmCallBack()
if err != nil {
	fmt.Printf("设置回调失败: %v\n", err)
	return
}

// 2. 启动报警监听
err = dev.StartListenAlarmMsg()
if err != nil {
	fmt.Printf("启动监听失败: %v\n", err)
	return
}

// 3. 停止报警监听（重要！）
defer dev.StopListenAlarmMsg()

// 报警事件将通过回调函数触发
// 监听期间程序保持运行
```

#### 支持的报警类型

- 移动侦测报警
- 遮挡报警
- 音频异常报警
- 硬盘满报警
- 硬盘故障报警
- 视频信号丢失报警
- 输入/输出报警
- 智能事件报警

#### 完整示例

参考 `examples/05_alarm_listen.go`

---

## 🧪 开发者测试

> ⚠️ **注意**：以下内容仅适用于**本项目的开发者**，想要运行项目自带的测试用例时使用。
> 
> **如果你只是想使用这个 SDK**，不需要运行测试，直接跳到 [快速开始](#快速开始) 部分即可。

### 1. 设置测试环境变量（仅用于测试）

本项目的测试用例需要连接真实设备，运行测试前需设置环境变量：

```bash
# Windows PowerShell
$env:HIK_IP="192.168.1.64"
$env:HIK_USER="admin"
$env:HIK_PASSWORD="your_password"

# Linux / macOS
export HIK_IP="192.168.1.64"
export HIK_USER="admin"
export HIK_PASSWORD="your_password"
```

### 2. 运行测试

```bash
# 运行所有测试
go test -v ./core/...

# 运行设备管理测试
go test -v ./core/ -run TestDevice

# 运行 PTZ 控制测试
go test -v ./core/ -run TestPTZ

# 运行基准测试（性能测试）
go test -v ./core/ -bench=. -benchmem

# 查看测试覆盖率
go test -v ./core/ -cover
```

### 3. 测试说明

- **测试用例仅用于开发者验证 SDK 功能**
- **普通用户使用 SDK 不需要运行测试**
- 如果没有设置环境变量或没有设备，测试会自动跳过：
  ```
  === RUN   TestDeviceLogin
      device_test.go:16: 跳过测试: 请设置环境变量 HIK_IP, HIK_USER, HIK_PASSWORD
  --- SKIP: TestDeviceLogin (0.00s)
  ```

---

## 📖 运行示例

配置好动态库路径后，可以直接运行示例测试：

```bash
# 进入示例目录
cd examples

# 修改测试文件中的 IP、用户名、密码
# 然后运行所有示例
go test -v

# 或运行特定示例
go test -v -run TestLoginMethods    # 登录示例
go test -v -run TestPTZControl      # PTZ控制示例
go test -v -run TestAlarmListen     # 报警监听示例
go test -v -run TestCruiseTrack     # 巡航轨迹示例
go test -v -run TestPTZAdvanced     # PTZ高级控制
go test -v -run TestErrorHandling   # 错误处理示例
```

### 示例说明

| 示例 | 文件 | 功能演示 |
|------|------|---------|
| 登录方式 | `login_test.go` | V30/V40 登录对比、动态IP解析 |
| PTZ 控制 | `ptz_control_test.go` | 云台移动、相机控制、预置点、回到原点 |
| 报警监听 | `alarm_listen_test.go` | 设置回调、监听报警事件 |
| 巡航轨迹 | `cruise_track_test.go` | 巡航路径配置、轨迹录制回放 |
| PTZ 高级 | `ptz_advanced_test.go` | 手动开始/停止、自动扫描、辅助设备 |
| 错误处理 | `error_handling_test.go` | HKError结构体、错误码说明 |

> 💡 **提示**：所有示例都是测试文件格式，使用 `go test` 运行，不会有 main 函数冲突

## ❓ 常见问题

### 1. 编译时报错 "C compiler gcc not found" 或 "cannot use nil as _Ctype_HWND value"

**原因**：未安装 C 编译器或未启用 CGO。

**解决方案**：

1. **确保 CGO 已启用**：
   ```bash
   # 检查 CGO 状态
   go env CGO_ENABLED
   
   # 如果输出是 0，需要启用
   export CGO_ENABLED=1  # Linux/macOS
   $env:CGO_ENABLED=1    # Windows PowerShell
   ```

2. **安装 C 编译器**：
   - **Windows**：安装 MinGW-w64，详见 [前置要求](#前置要求cgo-环境准备)
   - **Linux**：运行 `sudo apt-get install build-essential gcc`
   - **macOS**：运行 `xcode-select --install`

3. **验证安装**：
   ```bash
   gcc --version  # 应该显示版本信息
   ```

**关于 HWND 错误**：这是 Windows/Linux 类型差异导致的，已在最新版本中修复。请确保使用最新版本的 SDK。

### 2. 使用 SDK 需要配置设备信息的环境变量吗？

**完全不需要！** 设备信息直接在代码中传参：

```go
dev := core.NewHKDevice(core.DeviceInfo{
    IP:       "192.168.1.64",  // 直接写在代码里
    Port:     8000,
    UserName: "admin",
    Password: "password",
})
```

**需要先完成 SDK 库路径配置**（见上方"安装配置"部分），从海康官网下载 SDK 并配置到系统路径后即可使用。

**HIK_IP 等环境变量仅用于：**
- 运行本项目自带的测试用例 `go test ./pkg/...`
- 普通用户完全不需要

### 3. PTZControlWithSpeed 和 PTZControlWithSpeed_Other 的区别？

| 方法 | 需要预览 | 推荐度 | 说明 |
|------|---------|--------|------|
| `PTZControlWithSpeed_Other` | ❌ | ⭐⭐⭐⭐⭐ | **推荐**，不需要预览视频 |
| `PTZControlWithSpeed` | ✅ | ⭐⭐ | 需要先调用 `RealPlay_V40` |

**推荐使用 `PTZControlWithSpeed_Other`！**

详细说明：[docs/HANDLE_EXPLANATION.md](docs/HANDLE_EXPLANATION.md)

### 4. 为什么 PTZ 控制失败？

可能的原因：
- 设备不支持 PTZ 功能（普通固定摄像头没有云台）
- 通道号不正确（尝试 1, 2, 3... 不同的通道）
- 用户权限不足（检查用户是否有 PTZ 控制权限）
- 云台未连接或未启用（检查设备配置）
- 使用了错误的方法（推荐使用 `PTZControlWithSpeed_Other`）

### 5. 支持哪些设备？

支持海康威视全系列网络设备：
- 网络摄像机（IPC）
- 网络视频录像机（NVR）
- 数字视频录像机（DVR）
- 混合型 NVR/DVR

### 6. 如何处理视频数据？

SDK 提供 PS 流数据，你需要：
1. 解析 PS 流
2. 提取 H.264/H.265 编码数据
3. 使用解码库（如 FFmpeg）解码
4. 渲染显示

### 7. 为什么连接超时？

检查：
- 设备 IP 地址是否正确
- 网络连接是否正常
- 防火墙是否阻止
- 设备端口是否开放（默认 8000）

## 🏗️ 架构设计

### 核心特性
- **模块化设计**：各功能模块独立（auth登录、ptz云台、alarm报警）
- **统一PTZ控制器**：一个 `Controller` 管理所有PTZ操作（云台、相机、辅助设备）
- **优雅的错误处理**：统一的 `HKError` 结构体，包含240+错误码和详细描述
- **自动资源管理**：使用 defer 模式确保资源正确释放
- **两种控制模式**：自动计时（简单）+ 手动开始/停止（灵活）
- **可扩展接口**：清晰的接口设计，易于扩展新功能

### PTZ 控制器设计理念

v2.0+ 采用**统一控制器**设计，将云台移动、相机控制、辅助设备整合到一个 `Controller` 中：

```go
// v2.0+ 新设计（推荐）
ctrl := ptz.NewController(userID, channel)
ctrl.Right(5, 2*time.Second)    // 云台移动
ctrl.ZoomIn(1*time.Second)      // 相机控制
ctrl.LightOn()                  // 辅助设备
```

**优势：**
- ✅ 更简洁的API，只需创建一个控制器
- ✅ 统一的参数和返回值
- ✅ 统一的错误处理
- ✅ 减少代码重复

**两种控制模式：**
1. **自动计时模式**：`ctrl.Right(speed, duration)` - 简单，适合大多数场景
2. **手动模式**：`ctrl.StartRight(speed)` + `ctrl.StopRight()` - 灵活，适合复杂控制

### 最佳实践
```go
import (
	"log"
	"github.com/samsaralc/hiksdk/core"
	"github.com/samsaralc/hiksdk/core/auth"
	"github.com/samsaralc/hiksdk/core/ptz"
)

// 1. 使用 defer 确保资源释放
func main() {
    // 初始化SDK
    if err := auth.InitSDK(0, 0, 0, true); err != nil {
        log.Fatal(err)
    }
    defer auth.Cleanup() // 程序退出时清理 SDK
    
    // 登录设备
    cred := &auth.Credentials{IP: "192.168.1.64", Port: 8000, Username: "admin", Password: "password"}
    session, err := auth.LoginV40(cred)
    if err != nil {
        log.Fatal(err)
    }
    defer auth.Logout(session.LoginID) // 确保登出
    
    // 使用设备...
}

// 2. 错误处理（统一的 HKError）
session, err := auth.LoginV40(cred)
if err != nil {
    // 方式1：直接打印错误（推荐）
    log.Printf("登录失败: %v", err)
    // 输出: 登录设备(V40)失败，错误码: 1, 用户名或密码错误
    
    // 方式2：获取详细信息
    if hkErr, ok := err.(*core.HKError); ok {
        log.Printf("错误码: %d", hkErr.Code)
        log.Printf("错误描述: %s", hkErr.Msg)
        log.Printf("操作: %s", hkErr.Operation)
        log.Printf("JSON: %s", hkErr.JSON())
    }
    return
}

// 3. PTZ控制（统一控制器）
ctrl := ptz.NewController(session.LoginID, 1)

// 自动控制时长（简单）
ctrl.Right(5, 2*time.Second)

// 手动开始/停止（灵活）
ctrl.StartLeft(5)
time.Sleep(3*time.Second)
ctrl.StopLeft()
```

## 注意事项

1. **线程安全**：
   - SDK 初始化使用 `sync.Once`，保证线程安全
   - 设备操作建议在单个 goroutine 中进行
   - 回调函数会在单独的线程中执行

2. **资源管理**：
   - ✅ 务必使用 `defer dev.Logout()` 释放连接
   - ✅ 务必使用 `defer core.Cleanup()` 清理 SDK
   - ✅ 停止预览时会自动清理 cgo.Handle

3. **错误处理**：
   - 所有 API 都返回统一的 `*core.HKError` 错误对象
   - 包含错误码、错误描述、操作名称
   - 支持 JSON 序列化，方便日志记录
   - 建议使用类型断言获取详细错误信息

4. **设备限制**：
   - 某些功能受设备型号和固件版本限制
   - 建议在测试环境验证功能可用性
   - 使用 V40 版本的 API 获得更好的兼容性

5. **并发连接**：
   - 同一设备支持的并发连接数有限（通常 128-512）
   - 建议复用连接而非频繁创建/销毁
   - 可以使用连接池模式管理多个设备

## 性能优化

- 使用 `LoginV40` 替代 `LoginV30` 可获得更好的性能
- PTZ 控制建议使用 `PTZControlWithSpeed_Other` 而非 `PTZControlWithSpeed`
- 视频预览时注意处理数据流，避免缓冲区溢出
- 不使用时及时停止预览和监听，释放设备资源

## 依赖

本项目依赖海康威视官方 SDK 动态链接库：
- Windows: `HCNetSDK.dll`、`HCCore.dll` 及相关依赖库
- Linux: `libhcnetsdk.so`、`libhpr.so`、`libHCCore.so` 及相关依赖库

**获取方式**：从[海康威视开放平台](https://open.hikvision.com/download/5cda567cf47ae80dd41a54b3?type=10)下载对应平台的 SDK，并按照上方"安装配置"部分的说明配置到系统路径

## 许可证

MIT License

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系方式

如有问题或建议，请创建 Issue。

## 致谢

- 感谢海康威视提供的 SDK 支持。
- 感谢 百川8488 支持。
---

**⭐ 如果这个项目对你有帮助，请给个 Star！**
