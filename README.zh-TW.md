# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md)
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **非官方同人模組。** 與《詭秘之主》（作者 愛潛水的烏賊，閱文集團）的權利方無關。作者免費、非商業釋出（這是釋出方式的說明，並非許可條件）。

為《柏德之門3》加入《詭秘之主》的 22 條非凡途徑。任何職業都可以調製並服用魔藥成為非凡者，從序列9晉升到序列3。

- 魔藥：配方 + 主材料（或非凡特性）+ 輔助材料 → 在鍊金介面調製 → 服用
- 晉升：消化當前魔藥（長休、使用途徑能力）後，服用下一序列的魔藥
- 靈性（能力資源）、理智與瘋狂、途徑帶來的身體變化、散佈在世界各處的書籍（以書籍講解規則）
- 原版敵人中的非凡者：15 名首領是固定非凡者。與勢力群體戰鬥時，群體首領（等級最高的敵人）必定是非凡者，其餘成員有 10% 是非凡者（每個敵人固定）。17 級以上的首領最高可達序列4
- 6 家材料商店：翠綠樹叢入口的商人與蕈人聚落的鍊金術士（序列9·8），終焉光芒旅店的豎琴手軍需官與月出之塔的阿拉吉（7·6），丹瑟隆的飛斧與魔法雜物店（5~3）出售主材料和輔助材料（不出售配方）
- 擊敗非凡者會留下非凡特性；對其屍體施放“死者交談”即可得知該序列的配方
- 能力成長：所有途徑能力每升一級小幅增強（每 2 級傷害 +1），每晉升一個序列大幅增強（額外傷害、持續時間 +1 回合、豁免難度 +1）。提示中的“↑”表示數值會從初始值開始提升
- 神秘學工坊：成為學者途徑的工匠（序列6）後獲得“神秘學工坊箱”（第二幕的豎琴手軍需官也有出售）。把材料和基礎裝備放進箱子並使用“運作工坊”，即可製作一個匹配的配方（符咒、儀式材料、途徑裝備、封印物），多餘的材料會保留
- **百科**：[繁體中文](wiki/zh-TW/Home.md) 等 10 種語言 —— 途徑、序列、材料與商店、能力、非凡者敵人、封印物與文書的位置（**含劇透**）

## 劇透警告
途徑與序列名稱、魔藥材料、封印物和書籍內容直接取自原作小說。如果你還在閱讀原作，高序列（5~3）的名稱以及 `wiki/` 中包含後期劇情。部分原版首領持有非凡特性，因此也會透露《柏德之門3》的部分劇情。

## 需求
- **以單人遊戲為準。** 多人遊戲未經驗證。

| 型別 | 名稱 | 原因 |
|---|---|---|
| 必需 | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20 以上 | 核心規則：魔藥效果（授予能力）、瘋狂、以生命值或理智支付代價施法 |
| 必需 | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366)（補丁8需使用支援的最新版或分支） | 顯示角色建立介面的背景圖示等模組圖示。缺少時顯示為空白 |
| 相容（可選） | UnlockLevelCurve - Level 13-20 | 可達到高序列（5·4·3）的建議等級（14·17·20） |

- UnlockLevelCurve 不是依賴項。沒有它也能服用所有序列的魔藥，但低於建議等級服用時失控風險更高。一起使用時的載入順序：UnlockLevelCurve → 本模組。

### 沒有 Script Extender 時
遊戲可以啟動，但模組大部分功能不起作用。
- 服用魔藥不會獲得能力（不會成為非凡者）
- 不會出現背景的細分選擇選單（信仰告白、特性覺醒、加入聚會等）
- 靈性不足時無法以生命值或理智支付代價施法 —— 只會顯示並扣除靈性消耗，不足則無法施法
- 召喚物不會佔用靈性
- 無法運作神秘學工坊箱（無法在工坊製作）
- 長期瘋狂只會按固定順序附加一個階段，不會加深，也不會出現永久瘋狂
- 書籍不會放置在世界中（只能從商人處購買）
- 原版敵人不會成為非凡者，也無法透過“死者交談”獲得配方

## 安裝
- **模組管理器（推薦）**：在遊戲內模組管理器（mod.io）或 BG3 Mod Manager 中下載並啟用。
- **手動安裝**：把 `LotM_BeyonderPathways.pak` 放入 `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`，再在模組管理器中啟用。
- 建議開始新遊戲。

## 解除安裝 · 存檔相容
- 遊玩途中解除安裝時，仍保留本模組能力、狀態或物品的存檔可能損壞或在讀取時卡住。只建議在新遊戲中解除安裝。
- 模組資料夾名（`MOD_FOLDER`）改變時模組 UUID 也會改變，**舊存檔將無法使用。** 本版本中名稱已從 `SeerPathway` 改為 `LotM_BeyonderPathways`，因此舊測試版的存檔無法使用。
- 請透過選單中的“退出遊戲”關閉遊戲。強制關閉可能導致下次啟動時主選單卡住或模組被禁用。

## 語言
- 遊戲內文字：韓語（原文）、英語、簡體中文、繁體中文、俄語、西班牙語、拉美西班牙語、巴西葡萄牙語、德語、法語。原文以外的翻譯由 AI 製作並對照了《柏德之門3》官方術語，但未經母語者審校。
- 其他 BG3 支援的語言（義大利語、波蘭語、日語、土耳其語、烏克蘭語）顯示英語。缺少翻譯的句子會按 該語言 → 相近語言（拉美西班牙語 → 西班牙語，繁體 → 簡體）→ 英語 → 韓語 的順序顯示。
- Script Extender 的通知也使用同一套字串檔案，新增翻譯時會一併更新。

## UI 覆蓋 · 與其他模組的衝突
為了在鍊金介面加入“魔藥”分類，本模組會整體覆蓋 2 個原版 UI 檔案：
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

與修改相同檔案的 UI 模組（角色面板、鍊金介面改版等）一起使用時，只有載入順序靠後的模組檔案生效。本模組靠後時，其他模組對這些介面的修改會消失；靠前時，“魔藥”分類不會顯示（仍可在“藥水”列表中調製魔藥）。UI 檔案基於構建時提取的遊戲版本生成，若遊戲更新改變了這些介面，可能需要重新提取並構建。

## 已知問題
- 同一時刻出現多條通知時，會以 4.5 秒間隔逐條顯示（避免遊戲通知框卡住）。
- 沒有 Script Extender 時無法獲得封印物材料（序列5的非凡特性）。部分神奇物品與封印物的獲取途徑將陸續新增。
- 遊戲內沒有初始引導（起始物品、教程）。本 README 和世界中的書籍起到引導作用。
- 遊戲崩潰後，請在下次啟動後將 `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt`（崩潰前的模組記錄）附在錯誤報告中。僅在安裝 Script Extender 時生成。

## 回饋 · 錯誤回報
- 錯誤回報、功能建議、翻譯修正：[GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) —— 選擇表單即可看到需要填寫的項目
- 提問與自由討論：[GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- 如果遊戲崩潰，請附上 `LotM_trace_prev.txt`（見「已知問題」）。
- 也可以在 Nexus 頁面留言。

任何語言都可以。準備下一版本時會閱讀所有回饋，並在 Issue 中記錄是否採納及處理結果。
