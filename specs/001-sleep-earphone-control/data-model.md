# Data Model: Sleep A20 耳机控制界面

**Date**: 2025-11-04
**Purpose**: 定义应用状态数据结构和验证规则

## 概述

本文档定义前端应用的完整数据模型。
由于这是纯前端原型，所有数据存储在JavaScript对象和localStorage中。
数据模型采用嵌套对象结构，便于访问和更新。

---

## 核心数据实体

### 1. Earphone Device（耳机设备）

**Purpose**: 代表单只耳机（左耳或右耳）的物理状态和设置

**Schema**:

```javascript
{
  id: String,              // 设备唯一标识，如 "left" 或 "right"
  side: String,            // 耳机侧别，"left" | "right"
  connected: Boolean,      // 连接状态
  battery: Number,         // 电量百分比 0-100
  charging: Boolean,       // 是否正在充电
  mode: String,            // 音效模式，"normal" | "anc" | "transparent"
  volume: Number,          // 音量 0-100
  firmwareVersion: String  // 固件版本（仅用于显示，如 "1.2.0"）
}
```

**Validation Rules**:

| 字段 | 规则 | 错误处理 |
|------|------|----------|
| id | 必填，枚举值 "left" \| "right" | 抛出错误 |
| side | 必填，枚举值 "left" \| "right" | 抛出错误 |
| connected | Boolean类型 | 默认false |
| battery | 整数0-100 | 限制在0-100范围 |
| charging | Boolean类型 | 默认false |
| mode | 枚举 "normal" \| "anc" \| "transparent" | 默认"normal" |
| volume | 整数0-100，步进5 | 限制在0-100，四舍五入到最近的5倍数 |
| firmwareVersion | String，格式x.y.z | 默认"1.0.0" |

**State Transitions**（状态转换）:

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connected: 模拟连接
    Connected --> Disconnected: 电量耗尽/用户断开
    Connected --> Charging: 放入充电盒
    Charging --> Connected: 充满电
```

**Example Instance**（实例示例）:

```javascript
const leftEarphone = {
  id: "left",
  side: "left",
  connected: true,
  battery: 85,
  charging: false,
  mode: "normal",
  volume: 70,
  firmwareVersion: "1.2.0"
};
```

---

### 2. Audio Mode（音效模式）

**Purpose**: 定义耳机的工作模式类型和属性

**Schema**:

```javascript
{
  id: String,          // 模式ID，"normal" | "anc" | "transparent"
  name: String,        // 中文显示名称
  icon: String,        // 图标路径或SVG代码
  description: String, // 模式说明
  supportsIndependent: Boolean  // 是否支持左右耳独立设置
}
```

**Constants Definition**（常量定义）:

```javascript
const AUDIO_MODES = {
  normal: {
    id: "normal",
    name: "普通模式",
    icon: "assets/icons/mode-normal.svg",
    description: "标准音质，无降噪或增强",
    supportsIndependent: true
  },
  anc: {
    id: "anc",
    name: "降噪模式",
    icon: "assets/icons/mode-anc.svg",
    description: "主动降噪，隔绝环境噪音",
    supportsIndependent: true
  },
  transparent: {
    id: "transparent",
    name: "通透模式",
    icon: "assets/icons/mode-transparent.svg",
    description: "增强环境音，保持感知",
    supportsIndependent: true
  }
};
```

---

### 3. White Noise Asset（白噪音资源）

**Purpose**: 代表可播放的白噪音音频资源

**Schema**:

```javascript
{
  id: String,          // 唯一标识，如 "nature_rain"
  name: String,        // 中文名称，如 "雨声"
  category: String,    // 分类，见下方枚举
  audioPath: String,   // 音频文件路径（原型中可为null）
  duration: Number,    // 时长（秒），null表示循环
  coverImage: String,  // 封面图路径
  isFavorite: Boolean  // 是否收藏
}
```

**Category Enum**（分类枚举）:

```javascript
const WHITE_NOISE_CATEGORIES = {
  ambient: {
    id: "ambient",
    name: "遐噪",
    description: "环境白噪音"
  },
  nature: {
    id: "nature",
    name: "大自然",
    description: "自然声音（雨、风、鸟鸣）"
  },
  meditation: {
    id: "meditation",
    name: "冥想",
    description: "冥想音乐和频率"
  },
  water: {
    id: "water",
    name: "水流声",
    description: "海浪、溪流、瀑布"
  },
  life: {
    id: "life",
    name: "生活",
    description: "风扇、空调等生活白噪音"
  }
};
```

**Data Collection**（白噪音数据集）:

根据澄清结果，每类3-5个音效：

```javascript
const WHITE_NOISE_LIBRARY = [
  // 遐噪 (3个)
  { id: "ambient_white", name: "纯白噪音", category: "ambient", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "ambient_pink", name: "粉红噪音", category: "ambient", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "ambient_brown", name: "褐色噪音", category: "ambient", audioPath: null, duration: null, coverImage: null, isFavorite: false },

  // 大自然 (5个)
  { id: "nature_rain", name: "雨声", category: "nature", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "nature_thunder", name: "雷雨", category: "nature", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "nature_forest", name: "森林", category: "nature", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "nature_birds", name: "鸟鸣", category: "nature", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "nature_wind", name: "风声", category: "nature", audioPath: null, duration: null, coverImage: null, isFavorite: false },

  // 冥想 (4个)
  { id: "meditation_om", name: "Om唱诵", category: "meditation", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "meditation_tibetan", name: "颂钵", category: "meditation", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "meditation_binaural", name: "双耳节拍", category: "meditation", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "meditation_flute", name: "笛声", category: "meditation", audioPath: null, duration: null, coverImage: null, isFavorite: false },

  // 水流声 (4个)
  { id: "water_ocean", name: "海浪", category: "water", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "water_stream", name: "溪流", category: "water", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "water_waterfall", name: "瀑布", category: "water", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "water_drops", name: "水滴", category: "water", audioPath: null, duration: null, coverImage: null, isFavorite: false },

  // 生活 (3个)
  { id: "life_fan", name: "风扇", category: "life", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "life_ac", name: "空调", category: "life", audioPath: null, duration: null, coverImage: null, isFavorite: false },
  { id: "life_train", name: "火车", category: "life", audioPath: null, duration: null, coverImage: null, isFavorite: false }
];
```

---

### 4. Playback State（播放状态）

**Purpose**: 管理当前白噪音播放状态

**Schema**:

```javascript
{
  playing: Boolean,         // 是否正在播放
  currentTrackId: String | null,  // 当前播放的音效ID
  volume: Number,           // 播放音量 0-100
  loop: Boolean,            // 是否循环播放
  timer: Number | null,     // 定时关闭（分钟），null表示持续播放
  timerRemaining: Number | null,  // 剩余时间（秒）
  startTime: Number | null  // 播放开始时间戳
}
```

**Timer Options**（定时选项）:

```javascript
const TIMER_OPTIONS = [
  { value: null, label: "持续播放" },
  { value: 15, label: "15分钟" },
  { value: 30, label: "30分钟" },
  { value: 60, label: "60分钟" }
];
```

**Example**:

```javascript
const playbackState = {
  playing: true,
  currentTrackId: "nature_rain",
  volume: 50,
  loop: true,
  timer: 30,
  timerRemaining: 1620,  // 27分钟 = 1620秒
  startTime: 1699012345000
};
```

---

### 5. UI State（界面状态）

**Purpose**: 管理UI相关的临时状态

**Schema**:

```javascript
{
  batteryWarningDismissed: Boolean,  // 电量差异警告是否已关闭
  activeTab: String,                 // 当前激活的标签页（如有）
  findingDevice: String | null,      // 正在查找的设备 "left" | "right" | null
  notification: Object | null        // 当前显示的通知
}
```

**Notification Object**:

```javascript
{
  type: String,    // "info" | "warning" | "error" | "success"
  message: String, // 通知内容
  duration: Number // 显示时长（毫秒），null表示手动关闭
}
```

---

## 完整应用状态结构

### Root State Object

```javascript
const appState = {
  // 左耳机设备
  leftEarphone: {
    id: "left",
    side: "left",
    connected: true,
    battery: 85,
    charging: false,
    mode: "normal",
    volume: 70,
    firmwareVersion: "1.2.0"
  },

  // 右耳机设备
  rightEarphone: {
    id: "right",
    side: "right",
    connected: true,
    battery: 82,
    charging: false,
    mode: "normal",
    volume: 70,
    firmwareVersion: "1.2.0"
  },

  // 白噪音播放状态
  whiteNoise: {
    playing: false,
    currentTrackId: null,
    volume: 50,
    loop: true,
    timer: null,
    timerRemaining: null,
    startTime: null
  },

  // UI状态
  ui: {
    batteryWarningDismissed: false,
    activeTab: "control",
    findingDevice: null,
    notification: null
  }
};
```

---

## 数据验证函数

### Validator Utilities

```javascript
// 验证电量值
function validateBattery(value) {
  const num = parseInt(value, 10);
  if (isNaN(num)) return 50;  // 默认值
  return Math.max(0, Math.min(100, num));
}

// 验证音量值（步进5）
function validateVolume(value) {
  const num = parseInt(value, 10);
  if (isNaN(num)) return 50;
  const clamped = Math.max(0, Math.min(100, num));
  return Math.round(clamped / 5) * 5;  // 四舍五入到5的倍数
}

// 验证音效模式
function validateMode(value) {
  const validModes = ["normal", "anc", "transparent"];
  return validModes.includes(value) ? value : "normal";
}

// 验证设备侧别
function validateSide(value) {
  return (value === "left" || value === "right") ? value : "left";
}

// 验证白噪音ID
function validateTrackId(value) {
  const validIds = WHITE_NOISE_LIBRARY.map(track => track.id);
  return validIds.includes(value) ? value : null;
}
```

---

## 状态更新模式

### Update Functions

```javascript
// 更新单个设备属性
function updateEarphone(side, property, value) {
  const device = side === "left" ? appState.leftEarphone : appState.rightEarphone;

  // 验证值
  let validatedValue = value;
  switch (property) {
    case "battery":
      validatedValue = validateBattery(value);
      break;
    case "volume":
      validatedValue = validateVolume(value);
      break;
    case "mode":
      validatedValue = validateMode(value);
      break;
  }

  // 更新状态
  device[property] = validatedValue;

  // 持久化
  saveToLocalStorage();

  // 触发UI更新
  notifyStateChange(`earphone.${side}.${property}`, validatedValue);
}

// 更新播放状态
function updatePlayback(property, value) {
  if (property === "currentTrackId") {
    value = validateTrackId(value);
  }

  appState.whiteNoise[property] = value;
  saveToLocalStorage();
  notifyStateChange(`whiteNoise.${property}`, value);
}
```

---

## LocalStorage Schema

### Storage Format

```javascript
{
  version: "1.0",             // 数据版本，用于迁移
  timestamp: 1699012345000,   // 最后保存时间戳
  state: {
    leftEarphone: {...},      // 左耳设置
    rightEarphone: {...},     // 右耳设置
    whiteNoise: {...},        // 播放设置
    // 注意：ui状态不保存，每次重新初始化
  }
}
```

### Storage Key

```javascript
const STORAGE_KEY = "sleep_a20_settings_v1";
```

---

## 数据迁移策略

### Version Migration

```javascript
function migrateData(data) {
  const version = data.version || "0.0";

  if (version === "1.0") {
    return data;  // 当前版本，无需迁移
  }

  // 未来版本迁移逻辑
  // if (version === "0.9") {
  //   data.state.newField = defaultValue;
  //   data.version = "1.0";
  // }

  return data;
}
```

---

## 关系图

```mermaid
erDiagram
    APP_STATE ||--|| LEFT_EARPHONE : contains
    APP_STATE ||--|| RIGHT_EARPHONE : contains
    APP_STATE ||--|| PLAYBACK_STATE : contains
    APP_STATE ||--|| UI_STATE : contains
    PLAYBACK_STATE }o--|| WHITE_NOISE_ASSET : references
    WHITE_NOISE_ASSET }o--|| CATEGORY : belongs_to
```

---

## 性能考虑

### 数据量估算

| 数据类型 | 数量 | 估算大小 |
|----------|------|----------|
| 耳机设备 | 2个 | ~500 bytes |
| 播放状态 | 1个 | ~200 bytes |
| UI状态 | 1个 | ~100 bytes |
| 白噪音库 | 19个 | ~2KB（仅元数据） |
| **Total** | | **~3KB** |

localStorage限制通常为5-10MB，当前数据量远低于限制。

### 优化策略

- 仅保存必要数据到localStorage（排除UI临时状态）
- 使用debounce延迟保存（300ms）
- 批量更新状态，减少重渲染次数

---

## 后续文档

- **contracts/state-api.md**: 定义状态更新接口和事件
- **quickstart.md**: 开发环境和数据初始化指南
