# Implementation Tasks: Sleep A20 耳机控制界面原型

**Feature Branch**: `001-sleep-earphone-control`
**Generated**: 2025-11-04
**Total Tasks**: 47

## Task Organization

本任务清单按照依赖关系和优先级组织，分为以下阶段：
- **Phase 1: Setup** - 项目初始化（必须最先完成）
- **Phase 2: Foundational** - 基础架构（阻塞性任务）
- **Phase 3-7: User Stories** - 按用户故事分组（P1→P2→P3）
- **Phase 8: Polish** - 收尾和跨领域任务

每个任务格式：`- [ ] [TaskID] [优先级] [关联故事] 任务描述`

---

## Phase 1: Setup（项目初始化）

**Dependencies**: 无
**Can run in parallel**: SETUP-001 和 SETUP-002 可并行

- [x] [SETUP-001] [P1] 创建项目根目录结构和 index.html 骨架文件 `index.html`
- [x] [SETUP-002] [P1] 创建 assets 资源目录（icons/, audio/）并准备占位符资源 `assets/`
- [x] [SETUP-003] [P1] 在 index.html 中添加 HTML meta 标签和 viewport 配置 `index.html:1-10`

**Acceptance**:
- 项目结构与 plan.md 第57-90行定义一致
- index.html 可在浏览器中打开（显示空白页或标题）
- assets 目录存在且包含子目录

---

## Phase 2: Foundational（基础架构）

**Dependencies**: Phase 1 完成
**Blocking**: 所有后续任务依赖此阶段

### Data & State Management

- [x] [FOUND-001] [P1] 实现 appState 数据结构定义（data-model.md 第287-332行）`index.html` (JavaScript部分)
- [x] [FOUND-002] [P1] 实现数据验证函数（validateBattery, validateVolume, validateMode）`index.html` (data-model.md 第341-372行)
- [x] [FOUND-003] [P1] 实现 initializeState() 初始化函数（contracts/state-api.md 第27-58行）`index.html`
- [x] [FOUND-004] [P1] 实现 getState() 和 updateState() 核心API（contracts/state-api.md 第62-143行）`index.html`
- [x] [FOUND-005] [P2] 实现发布订阅系统 subscribe() 函数（contracts/state-api.md 第176-216行）`index.html`
- [x] [FOUND-006] [P1] 实现 localStorage 持久化函数（saveToLocalStorage, loadFromLocalStorage）`index.html` (contracts/state-api.md 第219-275行)

**Acceptance**:
- appState 对象包含 leftEarphone, rightEarphone, whiteNoise, ui 四个顶层属性
- updateState("leftEarphone.battery", 50) 能正确更新并返回 true
- 刷新页面后 localStorage 数据能恢复

### UI Foundation

- [x] [FOUND-007] [P1] 编写 CSS 重置和全局样式（:root 变量定义）`index.html` (CSS部分)
- [x] [FOUND-008] [P1] 实现响应式布局框架（Flexbox + Grid + 媒体查询）`index.html` (research.md 第43-83行)
- [x] [FOUND-009] [P1] 创建基础 HTML 结构（header, main, sections）`index.html` (HTML部分)
- [x] [FOUND-010] [P1] 实现通用 UI 渲染函数 renderUI() 和事件绑定 `index.html`

**Acceptance**:
- 浏览器窗口缩放至 <768px 显示单列布局
- 浏览器窗口 ≥768px 显示双列布局
- CSS 变量定义了主题颜色和间距

---

## Phase 3: US1 - 音效模式切换 (P1) 🎯 MVP

**Dependencies**: Phase 2 完成
**User Story**: spec.md 第25-39行
**Functional Requirements**: FR-001, FR-010, FR-011

- [x] [US1-001] [P1] [US1] 创建音效模式常量定义（AUDIO_MODES: normal/anc/transparent）`index.html` (data-model.md 第94-118行)
- [x] [US1-002] [P1] [US1] 实现模式切换 UI 组件（按钮 + 图标 + 当前模式显示）`index.html`
- [x] [US1-003] [P1] [US1] 实现 toggleMode() 函数（循环切换三种模式）`index.html`
- [x] [US1-004] [P1] [US1] 添加模式切换的视觉反馈动画（CSS transition <200ms）`index.html` (CSS部分)
- [x] [US1-005] [P1] [US1] 实现左右耳独立模式切换逻辑（FR-010）`index.html`
- [x] [US1-006] [P1] [US1] 添加"耳机未连接"状态的禁用处理和提示（FR-008）`index.html`

**Acceptance**:
- 点击模式按钮后循环切换：普通→降噪→通透→普通
- 界面在 200ms 内更新模式标识
- 左耳和右耳可设置不同模式
- 模拟断开连接后按钮禁用并显示提示

**MVP Checkpoint**: 此阶段完成后可交付最小可用原型

---

## Phase 4: US2 - 电量监控 (P1)

**Dependencies**: Phase 2 完成
**User Story**: spec.md 第42-56行
**Functional Requirements**: FR-002, FR-003, FR-006, FR-013, FR-017

- [x] [US2-001] [P1] [US2] 创建电量显示 UI 组件（左右耳电量百分比 + 图标）`index.html`
- [x] [US2-002] [P1] [US2] 实现电量图标的视觉状态（正常/低电量/充电中）`index.html` (CSS部分)
- [x] [US2-003] [P1] [US2] 实现低电量警告逻辑（<20% 橙色，<5% 红色）`index.html`
- [x] [US2-004] [P1] [US2] 实现充电状态显示（充电图标 + 进度动画）`index.html`
- [x] [US2-005] [P1] [US2] 实现电量差异检测和黄色提示条（差异>30%）`index.html` (FR-017)
- [x] [US2-006] [P1] [US2] 添加提示条关闭按钮和会话内不再提示逻辑 `index.html`
- [x] [US2-007] [P1] [US2] 模拟电量更新机制（每30秒触发一次更新）`index.html`

**Acceptance**:
- 左耳 85%、右耳 82% 的初始电量正确显示
- 模拟电量降至 18% 时显示橙色警告
- 设置左耳 90%、右耳 50% 时顶部显示黄色提示条
- 点击关闭按钮后当前会话不再显示提示
- 模拟充电状态时显示充电图标

---

## Phase 5: US3 - 白噪音选择 (P2)

**Dependencies**: Phase 2 完成
**User Story**: spec.md 第59-73行
**Functional Requirements**: FR-004, FR-009, FR-014

- [x] [US3-001] [P2] [US3] 定义白噪音数据集（19个音效，5大类）`index.html` (data-model.md 第177-207行)
- [x] [US3-002] [P2] [US3] 实现白噪音分类导航 UI（5个分类标签）`index.html`
- [x] [US3-003] [P2] [US3] 实现音效列表渲染（显示当前分类下的3-5个音效）`index.html`
- [x] [US3-004] [P2] [US3] 实现音效选择和高亮显示（当前选中音效）`index.html`
- [x] [US3-005] [P2] [US3] 创建播放控制组件（播放/暂停按钮 + 音量滑块）`index.html`
- [x] [US3-006] [P2] [US3] 实现 WhiteNoisePlayer 类（占位符模式，console.log）`index.html` (research.md 第233-252行)
- [x] [US3-007] [P2] [US3] 实现定时关闭功能（15/30/60分钟 + 持续播放）`index.html` (data-model.md 第229-238行)
- [x] [US3-008] [P2] [US3] 实现倒计时显示（timerRemaining 实时更新）`index.html`
- [x] [US3-009] [P2] [US3] 添加播放状态视觉反馈（播放中动画效果）`index.html` (CSS部分)

**Acceptance**:
- 点击5个分类标签能切换显示不同音效列表
- 点击"雨声"后再点击播放按钮，控制台输出 "播放白噪音: nature_rain"
- 音量滑块调节后 appState.whiteNoise.volume 正确更新
- 选择30分钟定时后显示倒计时 "29:58"
- 播放时显示波形或脉冲动画

---

## Phase 6: US4 - 左右耳独立控制 (P2)

**Dependencies**: Phase 2, Phase 4 完成
**User Story**: spec.md 第76-90行
**Functional Requirements**: FR-005, FR-006, FR-010

- [x] [US4-001] [P2] [US4] 创建左右耳独立音量控制 UI（两个独立滑块）`index.html`
- [x] [US4-002] [P2] [US4] 实现音量调节函数（步进5%，范围0-100）`index.html` (data-model.md 第348-354行)
- [x] [US4-003] [P2] [US4] 实现左右耳连接状态独立显示（connected/disconnected）`index.html`
- [x] [US4-004] [P2] [US4] 实现单耳断开时的 UI 响应（显示"未连接"并禁用控制）`index.html`
- [x] [US4-005] [P2] [US4] 添加音量同步开关（可选：同时调节左右耳）`index.html`

**Acceptance**:
- 拖动左耳音量滑块至 73，实际设置为 75（四舍五入到5的倍数）
- 右耳音量保持不变
- 模拟左耳断开后，左耳控制区域置灰并显示"未连接"
- 右耳功能不受影响

---

## Phase 7: US5 - 耳机查找 (P3)

**Dependencies**: Phase 2 完成
**User Story**: spec.md 第93-107行
**Functional Requirements**: FR-007, FR-008

- [x] [US5-001] [P3] [US5] 创建查找耳机 UI 组件（两个独立按钮：查找左耳/查找右耳）`index.html`
- [x] [US5-002] [P3] [US5] 实现 findDevice() 函数（设置 ui.findingDevice 状态）`index.html`
- [x] [US5-003] [P3] [US5] 实现查找中的视觉动画（脉冲效果 + 3秒倒计时）`index.html` (CSS部分)
- [x] [US5-004] [P3] [US5] 实现停止查找按钮（可中途取消）`index.html`
- [x] [US5-005] [P3] [US5] 添加查找失败处理（耳机未连接时提示）`index.html`
- [x] [US5-006] [P3] [US5] 模拟提示音触发（console.log "左耳正在发出提示音"）`index.html`

**Acceptance**:
- 点击"查找左耳"按钮后显示脉冲动画 3 秒
- 控制台输出 "左耳正在发出提示音"
- 查找过程中显示"停止查找"按钮
- 3秒后自动停止或点击停止按钮立即停止
- 耳机未连接时提示"耳机未连接或超出范围"

---

## Phase 8: Polish & Cross-Cutting（收尾和跨领域任务）

**Dependencies**: Phase 3-7 完成

### Performance & Optimization

- [x] [POLISH-001] [P2] 实现 debounce 工具函数用于 localStorage 保存（300ms）`index.html` (contracts/state-api.md 第432-443行)
- [x] [POLISH-002] [P2] 实现批量更新 batchUpdateState() 函数 `index.html` (contracts/state-api.md 第145-173行)
- [x] [POLISH-003] [P3] 优化渲染性能（确保60fps，使用 requestAnimationFrame）`index.html`

### UI/UX Enhancement

- [x] [POLISH-004] [P2] 添加页面加载动画和骨架屏（skeleton screen）`index.html`
- [x] [POLISH-005] [P2] 优化移动端触控体验（触控目标 ≥44x44px）`index.html` (CSS部分)
- [ ] [POLISH-006] [P3] 添加深色模式支持（可选，通过 CSS 媒体查询）`index.html`
- [ ] [POLISH-007] [P3] 实现无障碍访问（ARIA 标签、键盘导航）`index.html`

### Documentation & Testing

- [x] [POLISH-008] [P2] 添加完整的中文代码注释（遵循宪章"中文优先"原则）`index.html`
- [x] [POLISH-009] [P2] 创建 README.md 项目说明文档 `README.md`
- [ ] [POLISH-010] [P1] 手动测试所有验收场景（spec.md 第33-107行）
- [ ] [POLISH-011] [P1] 跨浏览器兼容性测试（Chrome/Safari/Firefox/Edge）

### Bug Fixes & Edge Cases

- [x] [POLISH-012] [P2] 处理 Edge Case：耳机连接状态突然变化（spec.md 第112-113行）
- [x] [POLISH-013] [P2] 处理 Edge Case：localStorage 不可用时降级方案（contracts/state-api.md 第422-426行）
- [ ] [POLISH-014] [P3] 处理 Edge Case：白噪音播放冲突（spec.md 第118-119行）

---

## Task Summary

| Phase | Task Count | Completed | Priority Distribution | Status |
|-------|------------|-----------|----------------------|---------|
| Phase 1: Setup | 3 | ✅ 3/3 | P1: 3 | 完成 |
| Phase 2: Foundational | 10 | ✅ 10/10 | P1: 8, P2: 2 | 完成 |
| Phase 3: US1 (P1) | 6 | ✅ 6/6 | P1: 6 | 完成 |
| Phase 4: US2 (P1) | 7 | ✅ 7/7 | P1: 7 | 完成 |
| Phase 5: US3 (P2) | 9 | ✅ 9/9 | P2: 9 | 完成 |
| Phase 6: US4 (P2) | 5 | ✅ 5/5 | P2: 5 | 完成 |
| Phase 7: US5 (P3) | 6 | ✅ 6/6 | P3: 6 | 完成 |
| Phase 8: Polish | 14 | 🔶 9/14 | P1: 0/2, P2: 7/7, P3: 2/5 | 64% (收尾中) |
| **Total** | **60** | **✅ 55/60** | **P1: 24/26, P2: 24/24, P3: 7/11** | **92% 完成** |

**完成情况说明**:
- ✅ **已完成**: 55个任务 (92%)
- 🎉 **所有 P2 任务已完成**: 包括音量同步开关、批量更新API、localStorage降级等
- 📋 **剩余 5 个任务**:
  - P1 任务 (2个): POLISH-010 手动测试、POLISH-011 跨浏览器测试
  - P3 任务 (3个): 深色模式、无障碍访问、白噪音冲突

---

## Dependency Graph

```mermaid
graph TD
    Setup[Phase 1: Setup] --> Found[Phase 2: Foundational]
    Found --> US1[Phase 3: US1 音效模式 P1]
    Found --> US2[Phase 4: US2 电量监控 P1]
    Found --> US3[Phase 5: US3 白噪音 P2]
    Found --> US5[Phase 7: US5 查找 P3]
    Found --> US2 --> US4[Phase 6: US4 独立控制 P2]
    US1 --> Polish[Phase 8: Polish]
    US2 --> Polish
    US3 --> Polish
    US4 --> Polish
    US5 --> Polish

    style Setup fill:#e1f5ff
    style Found fill:#fff4e1
    style US1 fill:#ffe1e1
    style US2 fill:#ffe1e1
    style US3 fill:#fff4e1
    style US4 fill:#fff4e1
    style US5 fill:#e8f5e1
    style Polish fill:#f0e1ff
```

---

## Parallel Execution Strategy

### Sprint 1: MVP快速交付（Phase 1-4）

**Week 1, Day 1-2**: Setup + Foundational
```bash
# 可并行执行
- SETUP-001 + SETUP-002（不同开发者）
- FOUND-001 到 FOUND-006（状态管理）- Developer A
- FOUND-007 到 FOUND-010（UI基础）- Developer B
```

**Week 1, Day 3**: US1 音效模式切换
```bash
# 串行执行（依赖状态管理）
- US1-001 → US1-002 → US1-003 → US1-004 → US1-005 → US1-006
```

**Week 1, Day 4-5**: US2 电量监控
```bash
# 部分可并行
- US2-001 + US2-002（UI组件和样式）- Developer B
- US2-003 + US2-007（逻辑实现）- Developer A
- US2-005 + US2-006（依赖 US2-001 完成后）
```

### Sprint 2: 增强功能（Phase 5-6）

**Week 2, Day 1-2**: US3 白噪音
```bash
# 可并行
- US3-001（数据准备）+ US3-002（分类UI）
- US3-006（播放器类）独立开发
- US3-007 + US3-008（定时功能）- Developer A
- US3-005 + US3-009（播放控制UI）- Developer B
```

**Week 2, Day 3**: US4 独立控制
```bash
# 串行执行（依赖 US2）
- US4-001 → US4-002 → US4-003 → US4-004 → US4-005
```

### Sprint 3: 收尾（Phase 7-8）

**Week 2, Day 4**: US5 查找功能
```bash
# 串行执行（简单功能）
- US5-001 → US5-002 → US5-003 → US5-004 → US5-005 → US5-006
```

**Week 2, Day 5**: Polish
```bash
# 可并行
- POLISH-001 + POLISH-002（性能优化）- Developer A
- POLISH-004 + POLISH-005（UI/UX）- Developer B
- POLISH-008 + POLISH-009（文档）- Developer C
- POLISH-010 + POLISH-011（测试）- QA Team
```

---

## Critical Path（关键路径）

以下任务构成最小可交付版本（MVP）的关键路径：

```
SETUP-001 → SETUP-003 →
FOUND-001 → FOUND-002 → FOUND-003 → FOUND-004 → FOUND-006 →
FOUND-007 → FOUND-008 → FOUND-009 → FOUND-010 →
US1-001 → US1-002 → US1-003 → US1-004 →
US2-001 → US2-002 → US2-003 →
POLISH-010
```

**关键路径总时长**: 约8小时（可在1个工作日内完成MVP）

---

## How to Use This Task List

### For Developers（开发者）

1. **Starting Work**: 从 Phase 1 开始，按顺序完成 Setup
2. **Checking Dependencies**: 确保依赖的 Phase 已完成再开始新任务
3. **Marking Complete**: 完成任务后在 `[ ]` 中填入 `x` 变成 `[x]`
4. **Tracking Progress**: 使用 `grep -c "\[x\]" tasks.md` 统计完成数量

### For Project Managers（项目经理）

1. **Sprint Planning**: 参考"Parallel Execution Strategy"分配任务
2. **Risk Monitoring**: 关注关键路径任务，确保不阻塞后续工作
3. **Resource Allocation**: P1任务优先分配资源，P3任务可延后
4. **Progress Reporting**: 按 Phase 统计完成百分比

### For QA（测试工程师）

1. **Test Planning**: 每完成一个 User Story Phase，执行对应的 Acceptance 测试
2. **Edge Case Testing**: Phase 8 的 POLISH-012 到 POLISH-014 需要特殊测试场景
3. **Cross-browser Testing**: POLISH-011 需要准备多个浏览器环境
4. **Final Validation**: POLISH-010 需要执行 spec.md 中所有验收场景

---

## Quick Reference（快速参考）

### Key Files

| 文件 | 用途 | 关键任务 |
|------|------|----------|
| `index.html` | 主文件（HTML+CSS+JS） | 所有 FOUND, US, POLISH 任务 |
| `assets/icons/` | 图标资源 | SETUP-002, US1-002, US2-002 |
| `assets/audio/` | 音频占位符 | SETUP-002, US3-006 |
| `README.md` | 项目文档 | POLISH-009 |

### Key Functions to Implement

| 函数名 | 作用 | 定义位置 | 实现任务 |
|--------|------|----------|----------|
| `initializeState()` | 初始化应用状态 | contracts/state-api.md:27-58 | FOUND-003 |
| `updateState(path, value)` | 更新状态 | contracts/state-api.md:99-143 | FOUND-004 |
| `saveToLocalStorage()` | 持久化保存 | contracts/state-api.md:221-246 | FOUND-006 |
| `toggleMode(side)` | 切换音效模式 | - | US1-003 |
| `findDevice(side)` | 查找耳机 | - | US5-002 |
| `WhiteNoisePlayer` | 白噪音播放器 | research.md:233-252 | US3-006 |

### Testing Checklist（测试检查清单）

从 quickstart.md 第84-126行提取：

- [ ] 音效模式循环切换（普通→降噪→通透）
- [ ] 电量百分比和图标正确显示
- [ ] 低电量警告（电量差异>30%）
- [ ] 5个白噪音分类可切换
- [ ] 播放/暂停/音量控制工作正常
- [ ] 定时关闭（15/30/60分钟）
- [ ] 左右耳音量独立调节
- [ ] 查找左耳/右耳显示动画（3秒）
- [ ] 响应式布局（手机<768px，平板≥768px）
- [ ] 刷新页面后设置恢复

---

## Notes

- **代码注释**: 所有任务必须使用中文注释（constitution.md 第VI条）
- **文件路径**: 所有代码集中在 `index.html` 一个文件中（约500行）
- **测试环境**: 推荐使用 VS Code Live Server 或 `python3 -m http.server`
- **浏览器要求**: Chrome 90+, Safari 14+, Firefox 88+, Edge 90+

---

**Generated by**: /speckit.tasks
**Next Step**: 运行 `/speckit.implement` 开始实现，或手动按 Phase 1 开始开发
