# td-kit-m

**TDesign 移动端设计规范 · v0.6**

一套给 AI 读的设计规范。不含任何工具、代码、生成能力——只有规范本身。

---

## 这是什么

不是组件库，是**设计约束的数据集**。

| 对比 | 组件库 | 这个包 |
|---|---|---|
| 面向 | 开发者手动调用 | 人读 / AI 读 |
| 包含 | 组件代码 | 设计约束 + 组件清单 + 缺口声明 |
| 作用 | 提供积木 | 定义「有哪些积木能用、怎么用、不能怎么用」 |

核心价值是**约束**：说清什么是对的，从而排除什么是错的。

---

## 里面有什么

```
td-kit-m/
├── README.md              本文
├── CHANGELOG.md           变更记录
├── DEPENDENCIES.md        数据来源和依赖
├── 01-rules/RULES.md      11 条硬约束
├── 02-tokens/
│   ├── tokens.css         115 个设计变量（CSS 自定义属性）
│   └── tokens.json        同一份数据，程序读取用
├── 03-components/
│   ├── components.json    54 个组件 + 变体维度
│   ├── classnames.json    官方 t-* 类名
│   ├── VUE-MAPPING.md     Figma 变体名 → Vue prop
│   ├── ICONS.md           图标用法
│   ├── EXPORT-ICONS.md    图标清单说明
│   └── icons/
│       ├── ALL-ICONS.json        2362 个图标索引
│       └── official-paths.json   44 个常用图标的 SVG path
├── 04-patterns/PATTERNS.md  11 种页面模式
└── 05-gaps/
    ├── GAPS.md            11 类组件缺口
    └── EXPORT.md          数据重新导出说明
```

---

## 数据规模

| 项 | 数量 |
|---|---|
| 设计变量 | 115 |
| 组件 | 54（Button 有 2280 种变体组合） |
| 图标 | 2362（outline 1332 + filled 1030） |
| 图标 SVG 路径 | 44 |
| 页面模式 | 11 |
| 组件缺口 | 11 类 |
| 硬约束 | 11 条 |

---

## 11 条硬约束

违反任何一条，产出即不合格。

| 编号 | 约束 | 防的是 |
|---|---|---|
| R1 | 不许发明设计值 | 自己编颜色、字号、间距 |
| R2 | 颜色必须走语义层 | 硬写 `#0052d9` 而不是 `--td-brand-color` |
| R3 | 组件必须用库里的 | 自己用 div 拼一个假的按钮 |
| R4 | 组件变体必须显式声明 | 只写 `t-button`，不写 variant/theme/size |
| R5 | 缺组件 → 标记 + 阻塞 | 悄悄换个差不多的组件糊弄过去 |
| R6 | 禁止糊弄行为 | 「差不多就行」「这次特殊」 |
| R7 | 移动端硬性规格 | 375px 基线、触控区 44px |
| R8 | 中文排版 | 中英文间空格、标点规范 |
| R9 | 产出结构 | 必须交付 html + vue + uirequest |
| R10 | 交付前自检 | 逐条核对 |

完整内容见 `01-rules/RULES.md`。

---

## 怎么用

### 给人看

按顺序读：

1. `01-rules/RULES.md` — 先知道什么不能做
2. `02-tokens/tokens.css` — 有哪些设计值
3. `03-components/components.json` — 有哪些组件
4. `05-gaps/GAPS.md` — 知道什么没有
5. `04-patterns/PATTERNS.md` — 常见页面怎么组

### 给 AI 看

把整个文件夹给它，让它先读完再动手。

---

## 缺组件怎么办

**不要自己造。** 在产出的 `uirequest` 里标记：

```
- DateRangePicker | 付款单列表的日期筛选 | 现有 DatePicker 只能选单日
```

这份清单会汇总成设计需求，推动组件库补全。

---

## 版本

当前 `v0.6`。变更见 `CHANGELOG.md`。
