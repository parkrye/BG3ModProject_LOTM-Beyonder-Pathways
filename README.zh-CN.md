# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **非官方同人模组。** 与《诡秘之主》（作者 爱潜水的乌贼，阅文集团）的权利方无关。作者免费、非商业发布（这是发布方式的说明，并非许可条件）。

为《博德之门3》加入《诡秘之主》的 22 条非凡途径。任何职业都可以调制并服用魔药成为非凡者，从序列9晋升到序列3。

- 魔药：配方 + 主材料（或非凡特性）+ 辅助材料 → 在炼金界面调制 → 服用
- 晋升：消化当前魔药（长休、使用途径能力）后，服用下一序列的魔药
- 灵性（能力资源）、理智与疯狂、途径带来的身体变化、散布在世界各处的书籍（以书籍讲解规则）
- 原版敌人中的非凡者：15 名首领是固定非凡者。与势力群体战斗时，群体首领（等级最高的敌人）必定是非凡者，其余成员有 10% 是非凡者（每个敌人固定）。17 级以上的首领最高可达序列4
- 6 家材料商店：翠绿林地入口的商人与蕈人聚落的炼金术士（序列9·8），终焉光芒旅店的竖琴手军需官与月出之塔的阿拉吉（7·6），丹瑟隆的飞斧与魔法杂物店（5~3）出售主材料和辅助材料（不出售配方）
- 击败非凡者会留下非凡特性；对其尸体施放“死者交谈”即可得知该序列的配方
- 能力成长：所有途径能力每升一级小幅增强（每 2 级伤害 +1），每晋升一个序列大幅增强（额外伤害、持续时间 +1 回合、豁免难度 +1）。提示中的“↑”表示数值会从初始值开始提升
- 神秘学工坊：成为学者途径的工匠（序列6）后获得“神秘学工坊箱”（第二幕的竖琴手军需官也有出售）。把材料和基础装备放进箱子并使用“运作工坊”，即可制作一个匹配的配方（符咒、仪式材料、途径装备、封印物），多余的材料会保留
- **百科**：[简体中文](wiki/zh-CN/Home.md) 等 10 种语言 —— 途径、序列、材料与商店、能力、非凡者敌人、封印物与文书的位置（**含剧透**）

## 剧透警告
途径与序列名称、魔药材料、封印物和书籍内容直接取自原作小说。如果你还在阅读原作，高序列（5~3）的名称以及 `wiki/` 中包含后期剧情。部分原版首领持有非凡特性，因此也会透露《博德之门3》的部分剧情。

## 需求
- **以单人游戏为准。** 多人游戏未经验证。

| 类型 | 名称 | 原因 |
|---|---|---|
| 必需 | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20 以上 | 核心规则：魔药效果（授予能力）、疯狂、以生命值或理智支付代价施法 |
| 必需 | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366)（补丁8需使用支持的最新版或分支） | 显示角色创建界面的背景图标等模组图标。缺少时显示为空白 |
| 兼容（可选） | UnlockLevelCurve - Level 13-20 | 可达到高序列（5·4·3）的建议等级（14·17·20） |

- UnlockLevelCurve 不是依赖项。没有它也能服用所有序列的魔药，但低于建议等级服用时失控风险更高。一起使用时的加载顺序：UnlockLevelCurve → 本模组。

### 没有 Script Extender 时
游戏可以启动，但模组大部分功能不起作用。
- 服用魔药不会获得能力（不会成为非凡者）
- 不会出现背景的细分选择菜单（信仰告白、特性觉醒、加入聚会等）
- 灵性不足时无法以生命值或理智支付代价施法 —— 只会显示并扣除灵性消耗，不足则无法施法
- 召唤物不会占用灵性
- 无法运作神秘学工坊箱（无法在工坊制作）
- 长期疯狂只会按固定顺序附加一个阶段，不会加深，也不会出现永久疯狂
- 书籍不会放置在世界中（只能从商人处购买）
- 原版敌人不会成为非凡者，也无法通过“死者交谈”获得配方

## 安装
- **模组管理器（推荐）**：在游戏内模组管理器（mod.io）或 BG3 Mod Manager 中下载并启用。
- **手动安装**：把 `LotM_BeyonderPathways.pak` 放入 `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`，再在模组管理器中启用。
- 建议开始新游戏。

## 卸载 · 存档兼容
- 游玩途中卸载时，仍保留本模组能力、状态或物品的存档可能损坏或在读取时卡住。只建议在新游戏中卸载。
- 模组文件夹名（`MOD_FOLDER`）改变时模组 UUID 也会改变，**旧存档将无法使用。** 本版本中名称已从 `SeerPathway` 改为 `LotM_BeyonderPathways`，因此旧测试版的存档无法使用。
- 请通过菜单中的“退出游戏”关闭游戏。强制关闭可能导致下次启动时主菜单卡住或模组被禁用。

## 语言
- 游戏内文本：韩语（原文）、英语、简体中文、繁体中文、俄语、西班牙语、拉美西班牙语、巴西葡萄牙语、德语、法语。原文以外的翻译由 AI 制作并对照了《博德之门3》官方术语，但未经母语者审校。
- 其他 BG3 支持的语言（意大利语、波兰语、日语、土耳其语、乌克兰语）显示英语。缺少翻译的句子会按 该语言 → 相近语言（拉美西班牙语 → 西班牙语，繁体 → 简体）→ 英语 → 韩语 的顺序显示。
- Script Extender 的通知也使用同一套字符串文件，新增翻译时会一并更新。

## UI 覆盖 · 与其他模组的冲突
为了在炼金界面加入“魔药”分类，本模组会整体覆盖 2 个原版 UI 文件：
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

与修改相同文件的 UI 模组（角色面板、炼金界面改版等）一起使用时，只有加载顺序靠后的模组文件生效。本模组靠后时，其他模组对这些界面的修改会消失；靠前时，“魔药”分类不会显示（仍可在“药水”列表中调制魔药）。UI 文件基于构建时提取的游戏版本生成，若游戏更新改变了这些界面，可能需要重新提取并构建。

## 已知问题
- 同一时刻出现多条通知时，会以 4.5 秒间隔逐条显示（避免游戏通知框卡住）。
- 没有 Script Extender 时无法获得封印物材料（序列5的非凡特性）。部分神奇物品与封印物的获取途径将陆续添加。
- 游戏内没有初始引导（起始物品、教程）。本 README 和世界中的书籍起到引导作用。
- 游戏崩溃后，请在下次启动后将 `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt`（崩溃前的模组记录）附在错误报告中。仅在安装 Script Extender 时生成。

## 反馈 · 错误报告
- 错误报告、功能建议、翻译修正：[GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) —— 选择表单即可看到需要填写的项目
- 提问与自由讨论：[GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- 如果游戏崩溃，请附上 `LotM_trace_prev.txt`（见“已知问题”）。
- 也可以在 Nexus 页面留言。

任何语言都可以。准备下一版本时会阅读所有反馈，并在 Issue 中记录是否采纳及处理结果。
