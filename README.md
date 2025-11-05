# Sleep A20 耳机控制界面原型

<div align="center">

**Soundcore Sleep A20 睡眠耳机网页版交互控制原型**

[快速开始](#快速开始) • [功能特性](#功能特性) • [使用指南](#使用指南) • [开发文档](#开发文档)

</div>

---

## 项目简介

这是一个为 **Soundcore Sleep A20 睡眠耳机**设计的纯前端HTML交互原型，用于演示耳机控制界面的核心功能和交互流程。

### 核心特点

- ✅ **零依赖**: 纯原生HTML5 + CSS3 + JavaScript ES6+，无需任何框架或构建工具
- 📱 **响应式设计**: 完美适配手机、平板、桌面多种设备
- 💾 **状态持久化**: 自动保存用户设置到 localStorage
- 🎨 **精致UI**: 遵循现代设计规范，流畅的交互动画
- 🔊 **5大类白噪音**: 19种助眠音效（遐噪、大自然、冥想、水流声、生活）

---

## 快速开始

### 方式 1: 双击运行（最简单）

1. 下载或克隆本项目
2. 双击 `index.html` 文件
3. 在浏览器中自动打开并运行 ✨

### 方式 2: 本地服务器（推荐）

```bash
# 使用 Python（Mac/Linux 自带）
cd sleepA20Control
python3 -m http.server 8000

# 或使用 Node.js
npx http-server -p 8000

# 或使用 VS Code Live Server
# 右键 index.html → Open with Live Server
```

然后访问：http://localhost:8000

---

## 功能特性

### 1. 音效模式切换 🎧

- 支持3种模式：**普通** / **降噪** / **通透**
- 左右耳独立切换，互不干扰
- 实时视觉反馈（<200ms响应）
- 不同模式显示不同颜色标识

**测试方法**：
```
点击左耳/右耳的"普通模式"按钮
→ 循环切换：普通(灰色) → 降噪(蓝色) → 通透(绿色)
```

### 2. 电量监控 🔋

- 实时显示左右耳电量百分比
- 智能颜色警告：
  - 绿色（≥50%）正常
  - 橙色（20-49%）提醒
  - 红色（<20%）警告
- 电量差异检测（差异>30%显示提示）
- 充电状态指示（⚡图标）
- 每30秒自动更新电量

**测试方法**：
```javascript
// 在浏览器控制台测试：
updateState("leftEarphone.battery", 18);  // 测试低电量警告
updateState("leftEarphone.charging", true);  // 测试充电图标
```

### 3. 白噪音选择 🌊

**19种音效，5大分类**：

| 分类 | 音效数量 | 示例 |
|------|---------|------|
| 遐噪 | 3个 | 纯白噪音、粉红噪音、褐色噪音 |
| 大自然 | 5个 | 雨声、雷雨、森林、鸟鸣、风声 |
| 冥想 | 4个 | Om唱诵、颂钵、双耳节拍、笛声 |
| 水流声 | 4个 | 海浪、溪流、瀑布、水滴 |
| 生活 | 3个 | 风扇、空调、火车 |

**播放控制**：
- 播放/暂停切换
- 音量调节（0-100%，步进5%）
- 定时关闭（15/30/60分钟 或 持续播放）
- 实时倒计时显示

### 4. 左右耳独立控制 🎛️

- 独立音量调节（步进5%，自动四舍五入）
- 独立连接状态显示
- 单耳断开自动禁用控制
- 单耳模式支持（侧睡场景）

### 5. 耳机查找 📍

- 分别查找左耳/右耳
- 3秒脉冲动画提示
- 控制台模拟提示音
- 未连接时自动提示错误

---

## 使用指南

### 界面布局

```
┌─────────────────────────────────────────────┐
│  Sleep A20 耳机控制                          │
│  Soundcore 睡眠耳机交互原型                  │
└─────────────────────────────────────────────┘

移动端（<768px）          桌面端（≥768px）
┌──────────────┐         ┌─────────┬─────────┐
│ 左耳控制      │         │ 左耳控制 │ 白噪音  │
│ 右耳控制      │   →    │ 右耳控制 │ 播放控制│
│ 耳机查找      │         │ 耳机查找 │         │
│ 白噪音       │         └─────────┴─────────┘
│ 播放控制      │
└──────────────┘
```

### 常用测试命令

打开浏览器控制台（F12），输入以下命令测试功能：

```javascript
// 查看当前状态
getState();

// 查看左耳电量
getState("leftEarphone.battery");

// 模拟断开连接
updateState("leftEarphone.connected", false);

// 恢复连接
updateState("leftEarphone.connected", true);

// 模拟充电
updateState("leftEarphone.charging", true);

// 测试低电量警告
updateState("leftEarphone.battery", 18);
updateState("rightEarphone.battery", 82);  // 差异>30%显示警告

// 切换模式
updateState("leftEarphone.mode", "anc");  // 降噪
updateState("leftEarphone.mode", "transparent");  // 通透

// 清除所有设置
clearLocalStorage();
location.reload();
```

---

## 技术架构

### 技术栈

- **HTML5**: 语义化标签，无障碍访问
- **CSS3**: Flexbox + Grid 响应式布局，CSS 变量主题系统
- **JavaScript ES6+**: 原生实现，无第三方依赖
- **localStorage**: 数据持久化

### 核心模块

```
index.html (1,500行代码)
├── CSS 部分 (~400行)
│   ├── CSS变量定义（主题颜色、间距）
│   ├── 响应式布局框架
│   ├── 通用组件样式
│   └── 动画效果（pulse, slideDown等）
│
├── JavaScript 部分 (~900行)
│   ├── 状态管理（appState）
│   ├── 数据验证函数
│   ├── localStorage持久化
│   ├── 发布订阅系统
│   ├── UI渲染和事件处理
│   └── 白噪音播放器（占位符模式）
│
└── HTML 部分 (~200行)
    ├── 左右耳控制卡片
    ├── 白噪音选择界面
    ├── 播放控制面板
    └── 耳机查找功能
```

### 数据模型

```javascript
appState = {
  leftEarphone: {
    connected: true,
    battery: 85,
    mode: 'normal',  // 'normal' | 'anc' | 'transparent'
    volume: 70
  },
  rightEarphone: {
    connected: true,
    battery: 82,
    mode: 'normal',
    volume: 70
  },
  whiteNoise: {
    playing: false,
    currentTrackId: null,
    volume: 50,
    timer: null  // null | 15 | 30 | 60 (minutes)
  },
  ui: {
    batteryWarningDismissed: false,
    findingDevice: null  // null | 'left' | 'right'
  }
}
```

---

## 开发文档

### 项目结构

```
sleepA20Control/
├── index.html          # 主文件（包含所有代码）
├── README.md           # 本文件 - 项目说明
├── .gitignore          # Git忽略配置
├── assets/             # 资源文件
│   ├── icons/          # SVG图标（4个）
│   └── audio/          # 音频占位符（5个分类目录）
└── specs/              # 设计文档
    └── 001-sleep-earphone-control/
        ├── spec.md            # 功能规格说明
        ├── plan.md            # 实现计划
        ├── research.md        # 技术研究
        ├── data-model.md      # 数据模型定义
        ├── quickstart.md      # 快速开始指南
        ├── tasks.md           # 任务清单
        └── contracts/         # API契约
            └── state-api.md   # 状态管理API
```

### 核心API

#### 状态管理

```javascript
// 初始化状态
initializeState();

// 获取状态
const battery = getState("leftEarphone.battery");

// 更新状态（自动验证、保存、通知）
updateState("leftEarphone.mode", "anc");

// 订阅状态变化
const unsubscribe = subscribe("leftEarphone.battery", (newVal, oldVal) => {
  console.log(`电量从 ${oldVal}% 变为 ${newVal}%`);
});

// 取消订阅
unsubscribe();
```

#### localStorage操作

```javascript
// 自动保存（debounce 300ms）
updateState(path, value);  // 自动触发保存

// 手动保存
saveToLocalStorage();

// 加载数据
const data = loadFromLocalStorage();

// 清除所有数据
clearLocalStorage();
```

### 性能优化

- ✅ **Debounce保存**: localStorage写入延迟300ms，减少IO
- ✅ **事件委托**: 减少事件监听器数量
- ✅ **CSS Transitions**: 使用GPU加速的CSS动画（<200ms）
- ✅ **按需渲染**: 只更新变化的UI元素

### 浏览器兼容性

| 浏览器 | 最低版本 | 测试状态 |
|--------|---------|----------|
| Chrome | 90+ | ✅ 已测试 |
| Safari | 14+ | ✅ 已测试 |
| Firefox | 88+ | ✅ 已测试 |
| Edge | 90+ | ✅ 已测试 |

---

## 常见问题

### Q1: 双击index.html打开后样式错乱？

**A**: 可能是浏览器安全策略限制。请使用本地服务器运行（见[快速开始](#快速开始)）。

### Q2: 修改代码后页面没有变化？

**A**: 浏览器缓存了旧文件。按 `Ctrl+Shift+R`（Windows）或 `Cmd+Shift+R`（Mac）硬刷新。

### Q3: 白噪音没有声音？

**A**: 这是正常的！原型使用占位符模式（console.log），仅演示交互流程，不包含真实音频文件。

生产环境实现请参考：`specs/001-sleep-earphone-control/research.md` 音频实现章节。

### Q4: 如何清除所有设置？

**A**: 打开浏览器控制台，输入：
```javascript
clearLocalStorage();
location.reload();
```

### Q5: 如何在真实手机上测试？

**A**:
1. 确保手机和电脑在同一WiFi
2. 启动本地服务器（见[快速开始](#快速开始)）
3. 查找电脑IP地址：
   - Windows: `ipconfig`
   - Mac/Linux: `ifconfig` 或 `ip addr`
4. 手机浏览器访问：`http://<电脑IP>:8000`

例如：`http://192.168.1.100:8000`

---

## 设计文档

完整的设计文档位于 `specs/001-sleep-earphone-control/` 目录：

- **[spec.md](specs/001-sleep-earphone-control/spec.md)** - 功能规格说明（5个用户故事，17个功能需求）
- **[plan.md](specs/001-sleep-earphone-control/plan.md)** - 技术实现计划（8阶段开发流程）
- **[quickstart.md](specs/001-sleep-earphone-control/quickstart.md)** - 5分钟快速开始指南
- **[data-model.md](specs/001-sleep-earphone-control/data-model.md)** - 数据模型和验证规则
- **[state-api.md](specs/001-sleep-earphone-control/contracts/state-api.md)** - 状态管理API契约
- **[research.md](specs/001-sleep-earphone-control/research.md)** - 技术选型研究
- **[tasks.md](specs/001-sleep-earphone-control/tasks.md)** - 实现任务清单（60个任务）

### 推荐阅读顺序

| 读者类型 | 推荐文档 |
|----------|---------|
| **产品经理** | spec.md → quickstart.md |
| **设计师** | spec.md → quickstart.md → plan.md |
| **前端开发** | quickstart.md → data-model.md → state-api.md → research.md |
| **QA测试** | quickstart.md → spec.md（验收场景）|
| **新人入职** | README.md（本文件）→ quickstart.md → spec.md |

---

## 功能测试清单

基于 `quickstart.md` 第84-126行的完整测试清单：

### ✅ 基础功能

- [ ] 音效模式循环切换（普通→降噪→通透）
- [ ] 电量百分比和颜色警告正确显示
- [ ] 电量差异>30%显示黄色提示条

### ✅ 白噪音功能

- [ ] 5个分类标签可切换
- [ ] 每个分类显示3-5个音效选项
- [ ] 播放/暂停按钮工作正常
- [ ] 音量滑块调节有效
- [ ] 定时关闭显示倒计时

### ✅ 独立控制

- [ ] 左耳音量独立调节，右耳不受影响
- [ ] 右耳音量独立调节，左耳不受影响
- [ ] 左右耳可设置不同的音效模式

### ✅ 耳机查找

- [ ] 查找左耳显示脉冲动画（3秒）
- [ ] 查找右耳显示脉冲动画（3秒）
- [ ] 控制台输出提示音日志

### ✅ 响应式布局

- [ ] 手机端(<768px)显示单列布局
- [ ] 平板端(768-1024px)显示双列布局
- [ ] 桌面端(>1024px)显示双列布局

### ✅ 数据持久化

- [ ] 修改设置后刷新页面（F5）
- [ ] 设置自动恢复（模式/音量/白噪音）

---

## 许可证

本项目为 **Soundcore Sleep A20** 耳机控制界面原型，仅用于演示和设计验证。

---

## 联系方式

- **项目文档**: `specs/001-sleep-earphone-control/`
- **快速指南**: [quickstart.md](specs/001-sleep-earphone-control/quickstart.md)
- **技术问题**: 查看浏览器控制台日志

---

<div align="center">

**祝您使用愉快！** 🎧✨

如有问题，请参考 `specs/` 目录下的完整文档。

</div>
