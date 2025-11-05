# State Management API Contract

**Date**: 2025-11-04
**Purpose**: 定义前端应用的状态管理接口和事件契约

## 概述

本文档定义应用状态的访问、修改和订阅接口。
虽然这是纯前端应用，但遵循契约设计原则有助于：
- 保证状态更新的一致性
- 便于测试和调试
- 支持未来扩展（如状态回放、撤销重做）

---

## API设计原则

1. **单向数据流**: 状态更新通过统一的`updateState()`函数
2. **不可变更新**: 不直接修改状态对象，总是创建新引用
3. **发布订阅**: 状态变更自动通知订阅者
4. **验证优先**: 所有输入值经过验证后才更新状态

---

## 核心API

### 1. State Initialization（状态初始化）

#### `initializeState()`

**Purpose**: 初始化应用状态，从localStorage恢复或使用默认值

**Signature**:
```javascript
function initializeState(): void
```

**Behavior**:
1. 尝试从localStorage加载保存的状态
2. 验证数据格式和版本
3. 合并默认值（补充缺失字段）
4. 初始化未保存的UI状态
5. 返回完整的appState对象

**Example**:
```javascript
// 应用启动时调用
document.addEventListener('DOMContentLoaded', () => {
  initializeState();
  renderUI();
});
```

**Error Handling**:
- localStorage不可用 → 使用内存状态
- 数据格式错误 → 使用默认值并记录警告
- 版本不匹配 → 尝试迁移或重置

---

### 2. State Access（状态访问）

#### `getState(path?: string)`

**Purpose**: 获取状态值（整个状态或指定路径）

**Signature**:
```javascript
function getState(path?: string): any
```

**Parameters**:
- `path` (optional): 状态路径，如 `"leftEarphone.battery"` 或 `"whiteNoise.playing"`

**Returns**:
- 如果path为空，返回整个appState对象的只读副本
- 如果path指定，返回该路径的值
- 如果路径不存在，返回undefined

**Examples**:
```javascript
// 获取整个状态
const state = getState();

// 获取特定值
const leftBattery = getState("leftEarphone.battery");  // 85
const playing = getState("whiteNoise.playing");        // false

// 访问不存在的路径
const invalid = getState("foo.bar");  // undefined
```

**Note**: 返回的是状态的只读副本，直接修改不会影响实际状态。

---

### 3. State Update（状态更新）

#### `updateState(path, value)`

**Purpose**: 更新状态的指定路径值

**Signature**:
```javascript
function updateState(path: string, value: any): boolean
```

**Parameters**:
- `path`: 状态路径，如 `"leftEarphone.mode"` 或 `"whiteNoise.volume"`
- `value`: 新值

**Returns**:
- `true`: 更新成功
- `false`: 更新失败（验证不通过或路径无效）

**Behavior**:
1. 验证输入值（类型、范围、枚举）
2. 更新状态对象
3. 触发持久化（debounce 300ms）
4. 通知订阅者
5. 返回结果

**Examples**:
```javascript
// 更新耳机模式
updateState("leftEarphone.mode", "anc");  // true

// 更新音量（自动验证并调整为5的倍数）
updateState("leftEarphone.volume", 73);  // true, 实际设置为75

// 无效值会被拒绝
updateState("leftEarphone.battery", 150);  // false, 超出范围
updateState("leftEarphone.mode", "invalid");  // false, 无效模式
```

**Validation Rules** (per data-model.md):
- `battery`: 0-100整数
- `volume`: 0-100整数，步进5
- `mode`: 枚举 "normal" | "anc" | "transparent"
- `connected`: Boolean
- `playing`: Boolean

---

### 4. Batch Update（批量更新）

#### `batchUpdateState(updates)`

**Purpose**: 一次更新多个状态值，只触发一次UI刷新

**Signature**:
```javascript
function batchUpdateState(updates: Array<{path: string, value: any}>): void
```

**Parameters**:
- `updates`: 更新数组，每项包含path和value

**Example**:
```javascript
// 同时更新多个值
batchUpdateState([
  { path: "leftEarphone.battery", value: 80 },
  { path: "rightEarphone.battery", value: 75 },
  { path: "whiteNoise.playing", value: true }
]);
```

**Benefits**:
- 减少渲染次数（只触发一次）
- 保证状态一致性（原子操作）
- 提升性能

---

### 5. State Subscribe（状态订阅）

#### `subscribe(path, callback)`

**Purpose**: 订阅状态变化，当指定路径值改变时调用回调

**Signature**:
```javascript
function subscribe(path: string, callback: Function): Function
```

**Parameters**:
- `path`: 状态路径或`"*"`（监听所有变化）
- `callback`: 回调函数 `(newValue, oldValue, path) => void`

**Returns**:
- 取消订阅函数

**Examples**:
```javascript
// 订阅左耳电量变化
const unsubscribe = subscribe("leftEarphone.battery", (newVal, oldVal, path) => {
  console.log(`电量从${oldVal}%变为${newVal}%`);
  updateBatteryDisplay(newVal);
});

// 订阅所有变化
subscribe("*", (newVal, oldVal, path) => {
  console.log(`${path} 已更新`);
});

// 取消订阅
unsubscribe();
```

**Use Cases**:
- UI组件自动更新
- 日志记录
- 调试工具
- 状态同步

---

### 6. State Persistence（状态持久化）

#### `saveToLocalStorage()`

**Purpose**: 手动保存状态到localStorage

**Signature**:
```javascript
function saveToLocalStorage(): void
```

**Behavior**:
1. 序列化当前状态（排除UI临时状态）
2. 添加版本和时间戳
3. 写入localStorage
4. 处理QuotaExceededError

**Auto-save Triggers**:
- `updateState()` 自动触发（debounced 300ms）
- `beforeunload` 事件触发（页面关闭前）

**Manual Call** (optional):
```javascript
// 关键操作后强制保存
updateState("whiteNoise.currentTrackId", "nature_rain");
saveToLocalStorage();  // 立即保存，不等待debounce
```

---

#### `loadFromLocalStorage()`

**Purpose**: 从localStorage加载状态

**Signature**:
```javascript
function loadFromLocalStorage(): Object | null
```

**Returns**:
- 成功：返回解析后的状态对象
- 失败：返回null

**Error Handling**:
```javascript
try {
  const data = loadFromLocalStorage();
  if (data) {
    mergeState(data);
  }
} catch (error) {
  console.error("加载设置失败", error);
  // 使用默认值
}
```

---

#### `clearLocalStorage()`

**Purpose**: 清除所有保存的设置，重置为默认值

**Signature**:
```javascript
function clearLocalStorage(): void
```

**Use Case**:
- 用户手动重置设置
- 清除测试数据
- 故障恢复

**Example**:
```javascript
// 重置按钮
document.getElementById("resetButton").addEventListener("click", () => {
  if (confirm("确定要重置所有设置吗？")) {
    clearLocalStorage();
    initializeState();
    renderUI();
  }
});
```

---

## 高级API

### 7. State Validation（状态验证）

#### `validateState(state)`

**Purpose**: 验证状态对象的完整性和有效性

**Signature**:
```javascript
function validateState(state: Object): {valid: boolean, errors: Array<string>}
```

**Returns**:
```javascript
{
  valid: true/false,
  errors: ["leftEarphone.battery: 超出范围", ...]
}
```

**Use Cases**:
- 从localStorage加载前验证
- 调试工具
- 单元测试

---

### 8. State Reset（状态重置）

#### `resetState(path?)`

**Purpose**: 重置状态为默认值

**Signature**:
```javascript
function resetState(path?: string): void
```

**Parameters**:
- `path` (optional): 指定路径，如 `"leftEarphone"` 或省略重置全部

**Examples**:
```javascript
// 重置左耳设置
resetState("leftEarphone");

// 重置整个应用
resetState();
```

---

## 事件系统

### Event Types

应用发出以下事件供外部监听：

```javascript
const STATE_EVENTS = {
  // 状态更新事件
  STATE_UPDATED: "state:updated",

  // 具体字段事件
  BATTERY_CHANGED: "earphone:battery",
  MODE_CHANGED: "earphone:mode",
  VOLUME_CHANGED: "earphone:volume",
  PLAYBACK_CHANGED: "whitenoise:playback",
  TRACK_CHANGED: "whitenoise:track",

  // 系统事件
  SAVED_TO_STORAGE: "system:saved",
  LOADED_FROM_STORAGE: "system:loaded",
  ERROR: "system:error"
};
```

### Event Listener

```javascript
// 监听特定事件
window.addEventListener(STATE_EVENTS.BATTERY_CHANGED, (event) => {
  const { side, battery } = event.detail;
  console.log(`${side}耳电量: ${battery}%`);
});
```

---

## 状态变更流程图

```mermaid
sequenceDiagram
    participant UI as UI Component
    participant API as updateState()
    participant Validator as Validator
    participant State as appState
    participant Storage as localStorage
    participant Subscribers as Subscribers

    UI->>API: updateState("leftEarphone.battery", 80)
    API->>Validator: validate(value)
    Validator-->>API: validated value
    API->>State: update appState
    API->>Storage: saveToLocalStorage (debounced)
    API->>Subscribers: notify("leftEarphone.battery", 80)
    Subscribers-->>UI: callback triggered
    UI->>UI: re-render
```

---

## Error Codes

| Code | 错误类型 | 说明 | 处理方式 |
|------|----------|------|----------|
| `INVALID_PATH` | 路径错误 | 状态路径不存在 | 返回false, 记录警告 |
| `INVALID_VALUE` | 值验证失败 | 值类型或范围不合法 | 返回false, 不更新 |
| `STORAGE_QUOTA_EXCEEDED` | 存储超限 | localStorage空间不足 | 清除旧数据或降级 |
| `STORAGE_UNAVAILABLE` | 存储不可用 | localStorage被禁用 | 使用内存状态 |
| `PARSE_ERROR` | 解析错误 | 数据格式损坏 | 使用默认值 |

---

## 性能考虑

### Debounce策略

```javascript
// 延迟保存，避免频繁写入
let saveTimer = null;
function debouncedSave() {
  clearTimeout(saveTimer);
  saveTimer = setTimeout(() => {
    saveToLocalStorage();
  }, 300);  // 300ms延迟
}
```

### 批量更新优化

```javascript
// 批量更新只触发一次订阅者通知
let batchMode = false;
let pendingNotifications = [];

function startBatch() {
  batchMode = true;
}

function endBatch() {
  batchMode = false;
  pendingNotifications.forEach(notify => notify());
  pendingNotifications = [];
}
```

---

## 测试契约

### Unit Test Examples

```javascript
describe("State API", () => {
  beforeEach(() => {
    initializeState();
  });

  test("updateState validates battery range", () => {
    expect(updateState("leftEarphone.battery", 150)).toBe(false);
    expect(getState("leftEarphone.battery")).toBe(85);  // 未改变
  });

  test("subscribe notifies on changes", (done) => {
    subscribe("leftEarphone.mode", (newVal) => {
      expect(newVal).toBe("anc");
      done();
    });

    updateState("leftEarphone.mode", "anc");
  });

  test("batch update triggers single render", () => {
    let renderCount = 0;
    subscribe("*", () => renderCount++);

    batchUpdateState([
      { path: "leftEarphone.battery", value: 80 },
      { path: "rightEarphone.battery", value: 75 }
    ]);

    expect(renderCount).toBe(1);  // 只触发一次
  });
});
```

---

## 接口总结表

| API | Purpose | 触发保存 | 触发通知 |
|-----|---------|----------|----------|
| `initializeState()` | 初始化状态 | 否 | 否 |
| `getState(path)` | 读取状态 | 否 | 否 |
| `updateState(path, value)` | 更新单个值 | 是(debounced) | 是 |
| `batchUpdateState(updates)` | 批量更新 | 是(debounced) | 是(一次) |
| `subscribe(path, callback)` | 订阅变化 | 否 | N/A |
| `saveToLocalStorage()` | 手动保存 | 是(立即) | 否 |
| `clearLocalStorage()` | 清除数据 | 是(立即) | 否 |
| `resetState(path)` | 重置状态 | 是(debounced) | 是 |

---

## 后续文档

- **quickstart.md**: 如何在实际代码中使用这些API
- **tasks.md**: 实现这些API的具体任务清单
