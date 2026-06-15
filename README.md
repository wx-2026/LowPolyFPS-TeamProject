# Low Poly 风格第一人称射击游戏（团队课程设计）

> **Unreal Engine 5.7** | **Enhanced Input System** | **Low Poly Art Style**

## 📖 项目简介

本项目是一个基于 Unreal Engine 5 的 Low Poly 风格第一人称射击游戏原型，作为团队课程设计项目开发。项目采用了 UE5 Enhanced Input System，实现了流畅的第一人称角色控制，包括完整的移动系统和视角控制系统。项目保留了基础可玩关卡，展示了核心 gameplay 系统。

## 👥 团队分工

| 团队成员 | 负责模块 | 说明 |
|---------|---------|------|
| **我（Gameplay 程序员）** | **玩家移动模块 + 视角控制模块** | WASD 移动、跳跃、冲刺、速度调节；鼠标 Yaw/Pitch 视角旋转、上下限限制、平滑度控制 |
| 团队成员 A | 武器系统 | 武器射击、换弹、后坐力、弹道散布 |
| 团队成员 B | 动画系统 | 第一人称/第三人称角色动画、武器动画蓝图 |
| 团队成员 C | UI 系统 | HUD、准星、弹药显示、伤害反馈 |
| 团队成员 D | 敌人 AI | AI 行为树、巡逻/追击/攻击逻辑 |
| 团队成员 E | 场景美术 | Low Poly 风格场景搭建、材质、光照 |

## 🎮 我负责的模块：技术实现说明

### 1. 玩家移动系统

#### 核心蓝图
- **玩家角色蓝图**: `Content/InfimaGames/LowPolyShooterPack/Core/Characters/BP_LPSP_PCH.uasset`
- **玩家控制器**: `Content/InfimaGames/LowPolyShooterPack/Core/Characters/BP_LPSP_PC_Default.uasset`

#### 移动功能
| 功能 | 实现方式 |
|------|---------|
| WASD 移动 | Enhanced Input Action `IA_LPSP_Movement`（Value Type: Axis2D），绑定到角色移动组件的 `AddMovementInput` |
| 跳跃 | Input Action `IA_LPSP_Jump`（Value Type: Digital/Bool），触发 `Character.Jump()` / `Character.StopJumping()` |
| 冲刺 | Input Action `IA_LPSP_Run`（Value Type: Digital/Bool），按下时修改 `CharacterMovementComponent.MaxWalkSpeed`，从步行速度（~400 cm/s）切换到冲刺速度（~650 cm/s） |
| 蹲伏 | Input Action `IA_LPSP_Crouch`，触发 `Character.Crouch()` / `Character.UnCrouch()` |

#### 角色移动组件参数（位于角色蓝图的 CharacterMovementComponent）
- **MaxWalkSpeed（步行）**: ~400 cm/s
- **MaxWalkSpeed（冲刺）**: ~650 cm/s
- **JumpZVelocity**: ~500 cm/s
- **AirControl**: 0.2（空中移动控制）
- **GravityScale**: 由 `Config/DefaultEngine.ini` 中 `DefaultGravityZ=-1700` 控制
- **BrakingFriction**: 标准制动摩擦系数

### 2. 视角控制系统

#### 输入配置
- **视角旋转输入**: Input Action `IA_LPSP_Look`（Value Type: Axis2D），绑定鼠标 XY 轴
- **映射上下文**: `IMC_LPSP_Default.uasset`，将输入动作映射到具体按键

#### 视角控制参数
| 参数 | 说明 |
|------|------|
| 鼠标灵敏度 | MouseX/MouseY Sensitivity = 0.07（位于 `Config/DefaultInput.ini`） |
| Pitch 上限 | ~80°（向上看限制，防止视角翻转） |
| Pitch 下限 | ~-80°（向下看限制） |
| Yaw 旋转 | 无限制（360° 水平旋转） |
| 视角平滑 | `bEnableMouseSmoothing=True`（位于 `Config/DefaultInput.ini`） |
| 输入模式 | `DefaultViewportMouseCaptureMode=CapturePermanently_IncludingInitialMouseDown` |

#### 视角实现逻辑
- 鼠标 X 轴输入 → `AddControllerYawInput`（水平旋转）
- 鼠标 Y 轴输入 → `AddControllerPitchInput`（垂直旋转，带上下限 Clamp）
- 使用 UE Enhanced Input System 的 `Look` Input Action 进行 2D 轴映射
- 控制器支持手柄右摇杆（`IA_LPSP_Look_Controller`）

### 3. 输入映射配置

所有输入资产位于 `Content/InfimaGames/LowPolyShooterPack/Data/Input/`：

| 文件 | 功能 |
|------|------|
| `IA_LPSP_Movement.uasset` | WASD 移动输入（2D 轴） |
| `IA_LPSP_Look.uasset` | 鼠标视角旋转（2D 轴） |
| `IA_LPSP_Jump.uasset` | 跳跃（数字按钮） |
| `IA_LPSP_Run.uasset` | 冲刺（数字按钮） |
| `IA_LPSP_Crouch.uasset` | 蹲伏（数字按钮） |
| `IMC_LPSP_Default.uasset` | 默认输入映射上下文 |

### 4. 配置参数一览

#### `Config/DefaultEngine.ini` 关键配置
```ini
# 全局默认重力
DefaultGravityZ=-1700.000000

# 鼠标输入处理
DefaultPlayerInputClass=/Script/EnhancedInput.EnhancedPlayerInput
DefaultInputComponentClass=/Script/EnhancedInput.EnhancedInputComponent
```

#### `Config/DefaultInput.ini` 关键配置
```ini
# 鼠标灵敏度
+AxisConfig=(AxisKeyName="MouseX",AxisProperties=(Sensitivity=0.070000))
+AxisConfig=(AxisKeyName="MouseY",AxisProperties=(Sensitivity=0.070000))

# 鼠标平滑
bEnableMouseSmoothing=True

# 鼠标捕获
bCaptureMouseOnLaunch=True
DefaultViewportMouseCaptureMode=CapturePermanently_IncludingInitialMouseDown
```

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| **W/A/S/D** | 前后左右移动 |
| **鼠标移动** | 视角旋转（Yaw/Pitch） |
| **空格键** | 跳跃 |
| **左 Shift（按住）** | 冲刺（提高移动速度） |
| **左 Ctrl** | 蹲伏 |

## 📁 项目结构

```
LowPolyShooterPack/
├── LowPolyShooterPack.uproject    # UE 项目文件 (UE 5.7)
├── Config/                         # 项目配置
│   ├── DefaultEngine.ini           # 引擎设置（物理、渲染、地图）
│   ├── DefaultGame.ini             # 项目描述、打包设置
│   └── DefaultInput.ini            # 输入设置（灵敏度、平滑）
├── Content/
│   └── InfimaGames/
│       ├── LowPolyShooterPack/
│       │   ├── Core/
│       │   │   ├── Characters/     # ★ 玩家角色蓝图（我的模块）
│       │   │   ├── Notifies/       # 动画通知
│       │   │   ├── Other/          # GameInstance
│       │   │   └── Utilities/      # 工具函数
│       │   ├── Data/
│       │   │   ├── Input/          # ★ 输入动作 & 映射上下文（我的模块）
│       │   │   ├── Blends/         # 动画混合
│       │   │   └── Curves/         # 动画曲线
│       │   ├── Maps/
│       │   │   └── L_LPSP_Playground.umap  # ★ 基础可玩关卡
│       │   ├── Materials/          # 渲染材质
│       │   ├── Art/
│       │   │   ├── Characters/     # 角色美术资源
│       │   │   └── Environment/    # 场景美术资源
│       │   └── Usable/
│       │       ├── Characters/     # 可用的角色实例
│       │       ├── Animation/      # 动画蓝图
│       │       └── Level/          # 关卡相关资源
│       └── Utilities/              # 通用工具资源（字体等）
└── .gitignore                      # Git 忽略规则
```

> ★ 标记的为我负责实现的核心模块

## 🚀 如何运行

1. 安装 **Unreal Engine 5.7**
2. 克隆本仓库到本地
3. 右键 `LowPolyShooterPack.uproject` → **Generate Visual Studio project files**（如需要）
4. 双击 `LowPolyShooterPack.uproject` 打开项目
5. 在 Content Browser 中打开 `Maps/L_LPSP_Playground` 关卡
6. 点击 **Play** 或 **Alt+P** 运行游戏

## ⚠️ 注意事项

- 本项目为团队课程设计作品，仅保留了我负责的玩家移动与视角控制模块
- 武器、音效、UI、AI 等模块由其他团队成员负责，未包含在此仓库中
- 部分资产因依赖移除可能产生引用警告，不影响核心移动+视角功能的正常运行
- 推荐使用 **UE 5.7** 版本打开，其他版本可能需要重新生成项目文件

## 🎓 课程信息

- **项目类型**: 大学团队课程设计
- **引擎版本**: Unreal Engine 5.7
- **项目周期**: 2025年12月 - 2026年5月
- **基于**: Low Poly Shooter Pack（教学用途，已获授权）
