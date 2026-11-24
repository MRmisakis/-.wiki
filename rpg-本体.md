ai修改方案
已按 12,000 字符一段、共 18 段顺序读完全文（208,713 字符，含 CSS、HTML 结构和全部 `<script>`）。下面是分析报告。

---

## 一、总体判断

这是一个**单文件、零依赖、原生 JS 的页游 Demo**，采用“表驱动 + 单一可变 state + 全量重绘”的结构。整体骨架是清晰的：编号小节从 `0. 常量` 到 `19. 启动` 共 26 个区块，命名基本自解释，关键路径（容器落位、冷却相位、战斗循环）已经抽出了统一入口。

问题不在“写得乱”，而在**三处系统性风险**：

1. **“先移除、后找位置”的落位写法**，在多条路径上会把物品真的弄丢（不可恢复），且日志还谎报“已放回原槽”。
2. **货币链路缺判空**，骨架数据本身就缺 `100002` 银币，找零一旦出现“银”必抛 `TypeError`，而调用点恰好是“先清空全部货币再补找零”。
3. **完全没有持久化**（正文也写明不写 localStorage），刷新即归零，唯一存档手段是手动导出 JSON。

下面按结构、流程、缺陷、性能、重构顺序展开。

---

## 二、规模与模块地图

| 项 | 事实 |
|---|---|
| 文件 | 单 HTML，208,713 字符（CSS ≈1.8 万，HTML ≈0.8 万，脚本 ≈18 万） |
| 依赖 | 无框架、无构建、无网络请求；`prompt/confirm` 直接用 |
| 浏览器要求 | ES2020（`?.`、`??`、展开）+ CSS `:has()` |
| 数据表 | `REQUIRED_TABLES` 12 张：items / monsters / players / exp / battle_areas / skills / companions / containers / equipment_slots / damage_types / attack_types / merchants，另有可选 gem.json、Eq_tags.json、home.json、Agriculture.json |
| 存档 | `kind:'rpg-character-save'`、`version:1`，纯 JSON 导出/导入，无 localStorage |
| 版本口径 | 文件名 0.0.015，页面自称 v4，内部有 `SECTION: v3/v4` 标记，`SAVE_VERSION=1` —— 四套版本号并存 |

**小节职责**

| 区块 | 内容 | 风险点 |
|---|---|---|
| 0–1 | 常量、骨架样例数据 | 骨架缺银币、缺 home/Agriculture（靠 `defaultHome()` 补） |
| 2–3 | 商人初始化、全局 `state` | `state` 40+ 字段混装容器/战斗/HOME/UI 窗口 |
| 4–4.5 | 表访问、档位/耐久/宝石/战斗锁/容器索引 `cid` | 访问器健全，`itemProps` 缺失时大量调用点未判空 |
| 5–5.5 | 表加载校验、gem/tag/存档 IO | 多文件导入有异步竞态 |
| 6 | 网格容器、`autoPlace`、`autoStoreToPlayer` | 核心，质量最好的一块 |
| 7 | 装备加成、`playerStats`、换角色 | `T_CRT` 加成被覆盖 |
| 8–8.5 | 战斗、技能、掉落、效果行、buff | 相位模型统一，效果行语义存在空转 |
| 9 | 主循环 `loop` | dt 上限 0.25，后台标签页会时间膨胀 |
| 10–10.6 | 商人、计价、战斗锁 UI、角色存档 | 计价双函数不一致、货款入仓库 |
| 11 | 渲染（16 个 `render*`） | 渲染函数会改 state（副作用） |
| 12–15.5 | 拖拽、装备/卸下、整理、物品菜单、容器窗/宝石窗 | 丢物 bug 集中区 |
| 16–19 | 重置世界、事件绑定、日志、启动 | `bind()` 里混了大量业务分支 |

---

## 三、运行时架构

```
JSON 表 ──mergeTable / importGems / importTags──► state.tables
                                                     │ itemProps/itemType/skillDef/itemName
                                                     ▼
   事件（click/pointer/keydown/change）──► 变更函数 ──► state（单一可变对象）
                                                     │
                              派生：playerStats / enemyStat / instPrice / walkContainers
                                                     │
                                    render*() ──innerHTML──► DOM ──listener──┐
                                                     ▲                        │
                                                     └────────────────────────┘
```

关键数据结构：

- **实例** `inst = {uid, itemId, qty, x, y, rotated, dur, rankKey, gems[], inner}`，`inner` 是嵌套容器实例（背包/安全箱物品也有内部空间）。
- **容器** `cont = {gridW, gridH, items[]}`；`state.bag` **不是独立容器**，而是 `state.equip.bag.inner` 的引用（`applyBagEquipment()` 里赋值）。这是全篇最容易踩的隐性耦合。
- **容器引用**：`cidOf(cont)` 分配自增 id 存 `cidMap`，对外用 `'c12'`、`'hotbar3'`、`'equip:bag'` 三种 spec 字符串寻址。支持任意层级嵌套，但也带来“对象被替换后旧 cid 指向僵尸容器”的问题（`state.bag`/`state.safe` 都是整体替换）。

---

## 四、运行流程图

### 1. 启动

```
boot()
 ├─ bind()                         // 19 组事件：表 IO / 战斗 / 技能槽 / 容器 / 拖拽 / 键盘 / HOME
 ├─ loadSkeleton()
 │   ├─ state.tables ← Skeleton()  // 12 张表 + buildTestItems()
 │   ├─ resetWorld(true)
 │   │   ├─ 清空 buff/resource/cd/技能槽 → syncSkillSlots(true)
 │   │   ├─ 重建 equip/bag/pocket/safe/storage/hotbar
 │   │   ├─ 装初始背包(300100) → applyBagEquipment() → state.bag = bag.inner
 │   │   ├─ startEquipment/startItems/startGoldCopper 分发
 │   │   │     └─ addMoney(raw) → autoStoreToPlayer → 货币先入 safe
 │   │   └─ playerStats() → hp/mp 满
 │   ├─ initMerchantSystem()        // gold / nextRefresh / 货架
 │   └─ renderAll()                 // 16 个 render* + applyLockUI + refreshModal
 ├─ setInterval(1000)               // 商人刷新判定 + 整块 renderMerchants()
 └─ requestAnimationFrame(loop)
```

### 2. 单帧主循环（所有系统共用一个 rAF）

```
loop(now)
 dt = min(0.25, (now-lastT)/1000)          // 后台切回会丢时间，不追帧
 ├─ tickItemCds(dt)         道具：pre → active → post → cd
 ├─ tickBuffs(dt)           玩家 buff/DoT/回复；敌方 buff/DoT/被 DoT 打死→onWin
 ├─ tickResources(dt)       药水持续回复池（hp/mp remaining）
 ├─ tickSkillStore(玩家)    技能同一套四相位
 ├─ tickSkillStore(敌方)
 ├─ updateCdOverlays()      每帧 querySelectorAll + 写样式
 ├─ updateSkillCds()
 ├─ tickHotbarGhost(dt)     快捷栏用尽后的残影
 ├─ tickHome(dt)            制造队列 / 农田 / 高效模式
 └─ 按 phase 分支
     ├ battle   : pAtkTimer/eAtkTimer += dt → 到点 → 自动技能? cast : 普攻
     │            （读条进度条按 timer/interval 渲染）
     ├ cooldown : 回复 + respawnLeft -= dt → 到点刷新怪 → battle
     └ idle     : 回复
 catch(err) → console.error + log('战斗循环异常')   // 不中断循环
 rAF(loop)
```

### 3. 战斗状态机

```
                enterBattle()
   idle ────────────────────────► battle ──enemy.hp<=0──► cooldown
     ▲                              │                       │
     │                              │ 我方 hp<=0            │ respawnLeft<=0
     │                              ▼                       ▼
     │                        recoverPrompt          新怪 → battle
     │                         │        │
     │              支付1000铜  │        │ 不恢复(hp=0)
     └─────────────────────────┴────────┘
                leaveBattle() 可从 battle/cooldown 直接跳出
```

`battleLock()` 覆盖 `battle / cooldown / recoverPrompt / dead`，锁仓库、商行、导入导出与 IO 按钮。

### 4. 冷却相位状态机（道具与技能、敌我共用）

```
castSkill()/useItemManual()
   │
   ├ pre>0 → phase=pre, left=pre ──left<=0──► phase=active → firePayload()
   └ pre=0 → 立即 phase=active（同一帧结算）
                                   │
                     active>0 ? left=active : post
                                   ▼
                                 post ──left<=0──► cd ──left<=0──► 删除条目
UI：applyCdOverlay 按 phase 上色，遮罩高度 = left/total
```

### 5. 拖拽落位决策树

```
pointerdown(.grid-item | .eq-slot.filled)
  ├ 仓库锁定? → return
  └ 建 ghost，记录 fromSpec/uid/size
pointerup
  ├ 位移 < 5px → 视为点击（左键不弹菜单）
  └ elementFromPoint
      ├ [data-eqslot]   → equipDropTo(slot)      // 直接穿装备
      ├ [data-hot]      → 仅可"使用类"物品 → hotbar[i]
      └ [data-container]→ 算 gx,gy → tryDrop()
            ├ 锁/自嵌套/AllowedContainers 校验
            ├ 目标格同 id 堆叠 → topUpAt()
            ├ 容器内任意同 id 堆叠 → tryMergeStack()
            ├ 同容器 → canPlace(ignoreUid) → 改 x/y
            ├ 跨容器 → 先 removeFromContByUid → stackInto / placeItem
            └ 放不下 → 回原位 → 回装备槽/快捷栏 → autoStoreToPlayer
                       → state.equipBagFallback(inst)   ★此处抛错
```

### 6. 自动入库优先级（0.0.015 已按上一轮结论落地）

```
autoStoreToPlayer(inst, opts)
  普通物品：背包 → 口袋 → 安全箱 → (opts.allowStorage) 仓库
  货币    ：安全箱 → 背包 → 口袋 → (opts.allowStorage) 仓库
  每一步：容器存在 && 有尺寸 && instAllowed && autoPlace（先合并、再首次适配扫描）
口袋：pocketUsable() 只判断自身 gridW/H>0，不再依赖是否装备背包 → 卸包不丢口袋内容 ✔
```

---

## 五、关键公式（便于调参时对照）

| 项 | 实现 |
|---|---|
| 伤害 | `max(1, round(ATK × 100/(100+DEF) × U(0.88,1.12) × (暴击?2:1) × 技能倍率))` |
| 暴击率 | `clamp(T_CRT × 0.05, 0.02, 0.75)`，`T_CRT = CRT × LUK × 0.01` |
| 攻击间隔 | `400 / SPD` 秒（SPD=100 → 4s/次） |
| 属性成长 | HP +8%/级×GP，MP +2%，STR/DEF/MGA/MGD +2，LUK +1 |
| 经验 | 按等级差分段取系数（1.20 → 0.14），`|diff|>40` 固定 100；命中后 ±5% 随机 |
| 装备卖价 | `ceil(Price × 耐久/100 × 商人回收率)` |
| 仓库升级 | `100×(rows-26)²`（rows<72），28 行时 400 铜 |
| 安全箱 | `spec.price × 100000` 铜：2×2 = 10 金 = 100 万铜 |
| 二级口袋 | 1000 金 = 1 亿铜 |

经济口径明显失衡：仓库升级 400 铜级，安全箱 100 万铜级，差 3 个数量级；而初始资金 175 铜 **连第一次死亡复活的 1000 铜都付不起**（虽然货币优先进安全箱，死后还在）。

---

## 六、缺陷清单

### P0 —— 丢数据 / 崩溃

| # | 位置 | 问题 | 后果 |
|---|---|---|---|
| 1 | `tryDrop()` 末段 | 调用 `state.equipBagFallback(inst)`，全文只有 `function equipBagFallback`，没挂到 `state` 上 | `TypeError`；此时物品已 `removeFromContByUid`，异常中断 → 物品在状态里悬空、界面消失 |
| 2 | `equipDropTo()` / `equipFromBag()` | 旧装备先被 `state.equip[slot]=inst` 覆盖，再 `autoStoreToPlayer(old)`；失败只打日志 | 旧装备**永久丢失**，日志还写“已放回原槽 / 卸下失败”（与事实相反） |
| 3 | `addMoneyToContainer()` | `makeInst()` 可能返回 `null`，未判空即 `autoPlace(cont, null)` → `itemProps(null.itemId)` | 骨架**没有 100002 银币**，任何产生“银”的找零必崩 |
| 4 | `payFromPlayer()` | 先删除**所有**容器内货币，再 `addMoneyToContainer(remain)` 补找零 | 补找零崩在 #3 或容器满 → 货币全灭；且会把整钱拆成金银铜，破坏原堆叠 |
| 5 | `sellToMerchant()` | 货款固定写 `state.storage`；商人 gold 已扣 | 仓库满 → 走“货币丢失”分支，卖东西反而亏钱 |
| 6 | `buyFromMerchant()` + `placePurchasedItem()` | 先全额扣款，逐件落位，失败件靠 `addMoneyToContainer(price)` 退款 | 退款再次失败 → 扣钱不发货；日志写“其余退款”但退款无保证 |
| 7 | 全局 | 无 localStorage / IndexedDB | 刷新即全部归零；唯一存档 = 手动导出 JSON |

### P1 —— 功能错误 / 体验断裂

| # | 位置 | 问题 |
|---|---|---|
| 8 | `syncSkillSlots()` ← `renderSkills()` | 4 槽全空时 `!some(Boolean)` 成立 → `defaultSkillSlots()` 自动回填，**无法清空技能槽**（渲染阶段改状态） |
| 9 | `buffModsOf()` / `tickBuffs()` | `left=0` 的即时属性效果被 `b.left<=0` 跳过且首帧过滤 → **零时长效果永远无效** |
| 10 | `playerStats()` | `COMBAT_ATTRS` 提供 `T_CRT` 加成入口，但末尾 `T_CRTm = CRTm*LUKm*0.01` 覆盖 → T_CRT buff 静默失效 |
| 11 | `tickHome()` | `timeSec*(1-effBuff/100)` 未夹紧；`buff>100` → left 为负 → 每帧产出一件并刷日志（帧率越高产出越快） |
| 12 | 全局 `keydown` | `Esc` 无条件 `hideModal()`，可关掉“战斗失败”面板；此后 `renderEnterButton` 仍可点，而 `enterBattle()` 有 `if(hp<=0) state.hp = ps.HP` → **1000 铜复活费形同虚设**；`btnLeave` 战斗中随时可点 = 无代价撤退 |
| 13 | `importCharacter()` | `state.pocket.gridW = data.pocket.gridW`、`state.safe.gridW` 无默认值 → 旧存档字段缺失时 `NaNpx` 布局，`pocketUsable()` 变 false，口袋不可用 |
| 14 | `applyBagEquipment()` | “修复口袋尺寸”分支条件 `pocketUsable() && !items.length`，内层又判 `!g.w||!g.h`，两者互斥 → **永不执行**，旧存档 0 尺寸口袋永远修不回来 |
| 15 | 存档 schema | 未保存 HOME 全套（`plots/pending/facLevel/farmLevel/restLevel/effActive`）、`buffs`、`itemCds`；导出再导入会丢家园进度 |
| 16 | `instPrice()` vs `instUnitPrice()` | 宝石卖价不乘档位，提示文案乘档位 → “看着值钱、卖得便宜” |
| 17 | `renderMerchants()` | 被 `setInterval(1s)` 整块重建 → 滚动位置/悬停被重置，1Hz 抖动持续存在 |
| 18 | `renderStorage()` + `scroll` 监听 | 每个 scroll 事件重建可视项 + 重设 inner 尺寸 → 长仓库滚动掉帧；且**无拖拽自动滚动** |
| 19 | `tryDrop()` 合并分支 | 部分合并后若最终落位失败直接 return，不 `renderAll()` → 数量显示滞后于实际 |
| 20 | `repack()` | 失败回滚用浅拷贝 `backup`，真实实例 x/y 已被改写 → 容器里变成“同 uid 的副本”，对象身份断链 |
| 21 | `equipBagFallback()` | 强塞 `(0,0)` 允许与既有物品重叠 → 破坏网格不变量，之后该格 `canPlace` 长期失败 |
| 22 | `renderEquip()` | 未装备背包时不渲染 bag 槽，只靠 `grid.dataset.eqslot='bag'` 整块兜底 → 玩家看不到“背包放哪” |
| 23 | `renderPlayer()` | `fmt()` 显示 CRT/T_CRT（1.001→"1"）→ 面板两个字段恒为 1 |
| 24 | CSS | `--text-strong`、`--gain` 从未定义（`.m-row .t`、`.h-plot.ready`） |
| 25 | `renderAreas()` / `renderHome()` | `_name`、`itemName()` 直接拼 innerHTML，未 `escHtml` → 导入 JSON 可注入 HTML |
| 26 | `importTables()` | 多文件并发，`hardReset` 由回调完成顺序决定 → 可能以 `soft:true` 跳过 `resetWorld`，新旧数据混用 |
| 27 | `checkAutoUse()` | 只在“敌方命中后”和 cooldown 帧调用 → DoT 掉血不触发自动喝药 |
| 28 | `tickBuffs()` | 玩家 DoT 不检查死亡 → idle 状态下 HP 可被 DoT 打到 0 却不 `onLose()` |
| 29 | `openItemMenu()` | “使用/放入快捷栏”只判断 `p.Use`，而 `useItemManual`/`isUsableItem` 还支持 `MaxHpResource/MaxMpResource/CureEffects` → 这类道具无菜单入口 |
| 30 | `splitOne()` | 物品在 hotbar/equip 时 `found.cont` 为 null → 返回 null，从这些位置镶嵌宝石静默失败 |
| 31 | `renderGemPanel()` | “装入宝石…”按钮只打日志，是占位分支 |
| 32 | `rollRankWithGroups()` | 传 `rollRank(true,1)` 即 `minLevelIgnore=true`，宝石掉落无视等级限制，与注释“受 minLevel 限制”相反 |

### P2 —— 死代码 / 未接通 / 一致性

- 死代码：`state.itemCd`、`state.itemCdTotal`、`updateGlobalCd()`（`#itemCdFill` 元素不存在）、`state.openCont`、`state.searchBag`、`state.dirty`、`state.message`、`home.resting`（`[data-rest]` 无对应元素）、`bindContainerPanel()`（空函数）、`currentOpenCont()`、`contSize()`、`findContByRef()`、`instSpecOf()`、`tryPutIntoBag()`、`sellUnitPrice()`。
- 表字段未接通：`monsters.GP/Cont`（从未参与战斗或掉落）、`battle_areas.simultaneousSpawn`（永远单怪）、`companions.json`（只有开关，不参与战斗）、`equipment_slots.weapon2`（无切换/双持逻辑）、`attack_types/damage_types`（只用于文案）、`Eq_tags` 的**装备**档位（`makeInst` 只给宝石 roll `rankKey`，装备掉落从不 roll）。
- 配置双源：`CELL=40` 与 `--cell:40px`；`HOTBAR_SLOTS=6` 与 `containers.hotbar.maxSlots`；`160` 行上限在 `renderStorage`/`btnStorageUp` 硬编码，配置里也有 `maxRows`。
- `state.safe` 初始化硬编码 `active:'2x2'`，若 `specs` 改了 id 则不匹配。
- `renderSafe` 购买：`unlocked.push(id)` 在“容量能否容纳”检查**之前**，检查失败直接 `return`，钱已扣、UI 未刷新。

---

## 七、性能分析

1. **全量重绘是主成本**：`renderAll()` 串行跑 16 个渲染函数，几乎每次拖拽/买卖/切角色都调用；仓库 160 行时 `renderStorage` 每次重设 inner 尺寸并清空可视项，scroll 事件直接触发它 → 滚动掉帧。
2. **每帧 DOM 写**：`updateCdOverlays()` 每帧 `querySelectorAll('.grid-item[data-uid],.slot[data-uid],.eq-slot[data-uid]')` 并操作 class，物品多时是稳定的每帧开销；`updateSkillCds()` 同理。建议只对“正在冷却的 uid 集合”做定向更新。
3. **派生函数无缓存**：`playerStats()` 每帧被 `renderPlayerBars`、`tickRegen`、`tickBuffs` 等多次调用，每次都 `equipFlatStats()` + 逐宝石 `gemStats()` 新建对象；`enemyStat()` 每次调用都 `buffModsOf()` 重建 12 键映射（`renderEnemy` 一次就 6 次）。建议加 `statsDirty` 标记缓存。
4. **主循环容错反而掩盖问题**：`try/catch` 包住整帧，P0#1 这类异常会变成“每帧一条 log”，而循环继续跑，容易被当成“偶发卡顿”。
5. **时间基准双轨**：游戏逻辑用 rAF 的 `dt`（上限 0.25，后台会膨胀），商人刷新用 `Date.now()`。切后台回来会出现“战斗没推进，商人却刷新了”。

---

## 八、修复建议（按性价比排序）

**第 1 步：修 4 个 P0，约 30 行，立即止住丢物与崩溃**

```js
// ① tryDrop 兜底：改成直调函数名，并兜住异常
if (!dest) { try { equipBagFallback(inst); } catch(e) { log('兜底失败：'+e.message,'bad'); } }

// ② 换装改为“先定位、后替换”（照 unequipToBag 的正确写法）
function swapEquip(slot, inst){
  const old = state.equip[slot];
  if (old && !autoStoreToPlayer(old)) { log('容器已满，无法换下 '+itemName(old.itemId),'bad'); return false; }
  removeFromContByUid(inst.uid);
  state.equip[slot] = inst;
  if (slot === 'bag') applyBagEquipment();
  return true;
}

// ③ 货币造币判空
const inst = makeInst(item.id, item.qty);
if (!inst) { log('货币定义缺失：'+item.id,'bad'); continue; }
```

**第 2 步：货币只保留一个最小单位**。当前铜/银/金三件物品 + `payFromPlayer` 全清再补是丢钱根源。建议内部只用 `copper` 数值，界面 `fmtMoney()` 负责展示；若必须保留物品形态，则改为“扣多少拆多少、只补差额、失败回滚”。

**第 3 步：把“渲染不得改状态”作为硬约束**。`renderPlayerBars` 里 clamp `hp`、`renderSkills` 里 `syncSkillSlots`、`renderPocket` 里改按钮文案，都在渲染期改数据。抽成 `ensureInvariants()` 在动作后调用一次。

**第 4 步：加持久化**。`localStorage['rpg.save.v1']` + 按 `SAVE_VERSION` 迁移，动作后 debounce 500ms 自动存；`importCharacter` 与启动共用同一个 `applySave(data)`，顺带修 #13/#14/#15。

**第 5 步：导入即规范化**。照 `normalizeGem()` 的思路补 `normalizeItems/normalizeMonsters/normalizePlayers`，缺 `_props`、缺 `Width/StackMaxSize/AllowedContainers` 一律补默认值并记警告，避免 `autoPlace(cont,null)` 这类穿透崩溃。

**第 6 步：性能**。`renderAll` 拆成 `renderPanel(name)` + 脏标记；`renderStorage` 的 scroll 用 `requestAnimationFrame` 节流；`updateCdOverlays` 只遍历 `Object.keys(state.itemCds)`；`playerStats` 加缓存。

**第 7 步：补完半成品**。装备档位 roll、`simultaneousSpawn`、随从出战、`weapon2` 切换——这些是“表里有字段、代码没接”的空档，留着会让人误以为已实现。

---

## 九、可直接执行的验收清单

1. 装满背包/口袋/安全箱后，把一件装备拖到已占用的装备槽 → 旧装备必须还在某个容器里。
2. 卖出价值 ≥1000 铜的物品（触发银币找零）→ 不报错、钱不少。
3. 把 4 个技能槽全部选“（空槽）” → 刷新面板后仍为空。
4. 死亡后在面板上按 `Esc`，再点“进入战斗” → HP 不应直接满血。
5. 战斗中先开仓库搜索再进战斗 → 搜索框清空、仓库遮罩出现、卖出按钮全灰。
6. 卸下背包 → 口袋内容、尺寸、按钮状态全部不变；再装备回去 → 背包内容仍在。
7. 导出角色 → 刷新页面 → 导入 → 等级/装备/仓库/技能槽一致（当前 HOME 一定丢，先确认可接受）。
8. 把 `home.json` 某设施 `eff.buff` 改成 150 → 制造不应变成每帧产出。
9. 导入一份缺 `gridW` 的旧存档 → 口袋不应变成 0 宽或 `NaN`。
10. 用含 `<img onerror=...>` 的物品名导入 `items.json` → 页面不应执行脚本（当前 `renderHome`/`renderAreas` 会）。

---

## 十、结论

**架构方向是对的**：表驱动 + 单一 `state` + 统一落位入口 + 统一冷却相位，这四点让后续加系统不需要动骨干；`cid` 容器引用也确实支撑起了“背包里的背包”这种复杂场景。0.0.015 相对上一版已经把“口袋独立、货币优先安全箱、自动入库收敛到一个入口”落实了。

**但现在不适合继续加功能**。P0 的 4 个点在“容器接近满”这种正常游玩状态下就会触发，且都是不可逆的数据损失；`payFromPlayer` 的“清空再补”是整个货币系统的结构性隐患。建议先做一轮“只修不加”的收敛版本（预计 150 行以内改动），把丢物、崩溃、Esc 绕过死亡惩罚、存档字段缺失这四类清掉，再谈装备档位、随从、多怪同屏这些半成品。