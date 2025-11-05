# Quick Start Guide: Sleep A20 耳机控制界面原型

**Date**: 2025-11-04
**Audience**: 新入职的前端/后端/QA/设计同学
**Time to Complete**: 5分钟

## 项目简介

这是一个纯前端HTML交互原型，用于演示Sleep A20睡眠耳机的控制界面。
无需安装任何框架或构建工具，直接在浏览器中打开即可运行。

---

## 前置条件（Prerequisites）

### 必需

- ✅ 现代Web浏览器（Chrome 90+, Safari 14+, Firefox 88+, Edge 90+）
- ✅ 文本编辑器（VS Code, Sublime Text, 或任何你喜欢的编辑器）

### 可选

- 📱 移动设备或浏览器开发者工具（测试响应式布局）
- 🌐 本地HTTP服务器（如需测试高级功能，可选）

---

## 快速开始（5分钟）

### Step 1: 克隆或下载项目

```bash
# 如果是Git仓库
cd ~/Desktop
git clone <repository-url> sleepA20Control
cd sleepA20Control
```

或直接下载项目文件夹。

### Step 2: 查看项目结构

```
sleepA20Control/
├── index.html          # 主文件（打开这个）
├── assets/             # 资源文件（图标、音频）
│   ├── icons/
│   └── audio/
├── specs/              # 设计文档
│   └── 001-sleep-earphone-control/
│       ├── spec.md
│       ├── plan.md
│       ├── data-model.md
│       └── contracts/
└── README.md
```

### Step 3: 运行原型

#### 方式 A: 直接双击（最简单）

1. 找到 `index.html` 文件
2. 双击打开（会在默认浏览器中运行）
3. ✅ 完成！

#### 方式 B: 使用本地服务器（推荐）

```bash
# 方法1: 使用Python（Mac/Linux自带）
cd sleepA20Control
python3 -m http.server 8000

# 方法2: 使用Node.js的http-server
npx http-server -p 8000

# 方法3: 使用VS Code的Live Server扩展
# 右键index.html → Open with Live Server
```

然后在浏览器访问：`http://localhost:8000`

---

## 功能测试清单

打开原型后，按以下顺序测试功能：

### ✅ 基础功能

- [ ] **音效模式切换**: 点击模式按钮，观察"普通→降噪→通透"循环
- [ ] **电量显示**: 查看左右耳电量百分比和图标
- [ ] **低电量警告**: 如果电量差异>30%，顶部显示黄色提示条

### ✅ 白噪音功能

- [ ] **分类浏览**: 点击5个分类（遐噪/大自然/冥想/水流声/生活）
- [ ] **音效选择**: 每个分类下有3-5个选项可选
- [ ] **播放控制**: 点击播放/暂停按钮
- [ ] **音量调节**: 拖动音量滑块（0-100%）
- [ ] **定时关闭**: 选择15/30/60分钟或持续播放

### ✅ 独立控制

- [ ] **左耳音量**: 调节左耳音量滑块，右耳不受影响
- [ ] **右耳音量**: 调节右耳音量滑块，左耳不受影响
- [ ] **独立模式**: 左右耳可设置不同的音效模式

### ✅ 耳机查找

- [ ] **查找左耳**: 点击"查找左耳"按钮，界面显示查找动画（3秒）
- [ ] **查找右耳**: 点击"查找右耳"按钮，界面显示查找动画（3秒）
- [ ] **停止查找**: 查找过程中可中途取消

### ✅ 响应式布局

- [ ] **手机端**: 缩小浏览器窗口至<768px，观察单列布局
- [ ] **平板端**: 调整窗口至768-1024px，观察双列布局
- [ ] **桌面端**: 调整窗口至>1024px，观察双列布局

### ✅ 数据持久化

- [ ] **设置保存**: 修改任意设置（音量/模式/白噪音）
- [ ] **刷新页面**: 按F5刷新浏览器
- [ ] **设置恢复**: 确认之前的设置已自动恢复

---

## 开发者工具使用

### Chrome DevTools快捷键

| 功能 | Windows/Linux | macOS |
|------|---------------|-------|
| 打开开发者工具 | `F12` 或 `Ctrl+Shift+I` | `Cmd+Option+I` |
| 切换设备模式 | `Ctrl+Shift+M` | `Cmd+Shift+M` |
| 刷新页面 | `F5` 或 `Ctrl+R` | `Cmd+R` |
| 硬刷新（清除缓存） | `Ctrl+Shift+R` | `Cmd+Shift+R` |

### 查看应用状态

1. 打开 DevTools → Console 标签页
2. 输入以下命令查看当前状态：

```javascript
// 查看完整状态
console.log(getState());

// 查看左耳电量
console.log(getState("leftEarphone.battery"));

// 查看白噪音播放状态
console.log(getState("whiteNoise.playing"));
```

### 手动修改状态

```javascript
// 修改左耳电量为50%
updateState("leftEarphone.battery", 50);

// 切换到降噪模式
updateState("leftEarphone.mode", "anc");

// 开始播放白噪音
updateState("whiteNoise.playing", true);
```

### 查看localStorage

1. DevTools → Application 标签页
2. 左侧 Storage → Local Storage → `file://` 或 `http://localhost:8000`
3. 找到 `sleep_a20_settings_v1` 键
4. 查看或编辑JSON数据

---

## 常见问题（FAQ）

### Q1: 双击index.html打开后样式错乱？

**A**: 可能是浏览器安全策略限制。尝试使用本地服务器（见Step 3方式B）。

### Q2: 修改代码后页面没有变化？

**A**: 浏览器可能缓存了旧文件。按 `Ctrl+Shift+R`（Windows）或 `Cmd+Shift+R`（Mac）硬刷新。

### Q3: 白噪音没有声音？

**A**: 这是正常的！原型使用占位符音频，仅演示播放控制交互，不包含真实音频文件。

### Q4: localStorage数据如何清除？

**A**: 打开DevTools → Console，输入：
```javascript
clearLocalStorage();
location.reload();
```

### Q5: 如何在真实手机上测试？

**A**:
1. 确保手机和电脑在同一WiFi
2. 启动本地服务器（见Step 3方式B）
3. 查找电脑IP地址（Windows: `ipconfig`, Mac/Linux: `ifconfig`）
4. 手机浏览器访问 `http://<电脑IP>:8000`

例如：`http://192.168.1.100:8000`

---

## 代码结构导览

### HTML部分（约150行）

```html
<!-- 1. Meta信息和标题 -->
<head>
  <meta charset="UTF-8">
  <title>Sleep A20 控制界面</title>
  ...
</head>

<!-- 2. 页面结构 -->
<body>
  <div id="app">
    <!-- 电量显示区 -->
    <!-- 模式切换区 -->
    <!-- 白噪音选择区 -->
    <!-- 控制按钮区 -->
  </div>
</body>
```

### CSS部分（约200行）

```css
/* 1. CSS变量（主题颜色、间距） */
:root {
  --primary-color: #4A90E2;
  --battery-low: #FF6B6B;
  ...
}

/* 2. 布局样式（Flexbox + Grid） */
.container { ... }

/* 3. 组件样式（按钮、滑块、卡片） */
.btn { ... }

/* 4. 响应式媒体查询 */
@media (min-width: 768px) { ... }
```

### JavaScript部分（约150行）

```javascript
// 1. 常量和配置
const STORAGE_KEY = "sleep_a20_settings_v1";

// 2. 状态定义
const appState = { ... };

// 3. 核心函数
function initializeState() { ... }
function updateState(path, value) { ... }
function renderUI() { ... }

// 4. 事件监听
document.getElementById("modeBtn").addEventListener("click", ...);

// 5. 初始化
document.addEventListener("DOMContentLoaded", init);
```

---

## 下一步学习路径

### 初学者（0-1年经验）

1. 📖 阅读 `spec.md` - 了解功能需求
2. 📖 阅读 `data-model.md` - 理解数据结构
3. 🔍 打开 `index.html` - 对照代码和文档
4. ✏️ 尝试修改CSS颜色 - 体验即时反馈
5. ✏️ 添加一个新的白噪音选项 - 练习数据操作

### 进阶（1-3年经验）

1. 📖 阅读 `contracts/state-api.md` - 理解状态管理模式
2. 🔍 实现发布订阅模式 - 解耦UI更新逻辑
3. ✏️ 添加单元测试 - 验证状态管理函数
4. ✏️ 实现撤销/重做功能 - 练习不可变数据
5. 📊 添加性能监控 - 测量渲染时间

### 高级（3+年经验）

1. 🏗️ 重构为模块化结构 - ES6 Modules或构建工具
2. 🎨 添加CSS动画库 - 提升交互体验
3. ♿ 改进无障碍访问 - ARIA标签和键盘导航
4. 🚀 优化性能 - Virtual DOM或增量渲染
5. 📦 打包为PWA - Service Worker和离线支持

---

## 相关文档链接

- [功能规格说明](./spec.md) - 详细需求和验收标准
- [实现计划](./plan.md) - 技术选型和架构决策
- [技术研究](./research.md) - 技术选型的调研过程
- [数据模型](./data-model.md) - 状态结构和验证规则
- [状态API契约](./contracts/state-api.md) - 状态管理接口定义

---

## 获取帮助

### 遇到问题？

1. 🔍 查看浏览器Console是否有错误信息
2. 📖 重新阅读本文档的"常见问题"章节
3. 💬 询问团队成员或导师
4. 🐛 在项目Issue追踪器中报告Bug

### 团队协作

- **Slack频道**: #sleep-a20-prototype
- **Code Review**: 提交PR前请先自测所有功能
- **文档更新**: 发现文档错误请及时提出

---

## 预期输出

完成本指南后，你应该能够：

✅ 独立运行原型并测试所有功能
✅ 理解项目的文件结构和代码组织
✅ 使用开发者工具调试和查看状态
✅ 根据设计文档找到对应的代码实现
✅ 自信地开始代码修改和功能扩展

---

**祝开发愉快！有任何问题随时联系团队。** 🚀
