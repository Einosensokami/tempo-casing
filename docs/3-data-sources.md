# 交件文件 3：資料來源標註

《Tempo Casing: 平安夜》｜永恆戰神

規則：畫面上每一個「不是我們自己寫出來的」素材，都要寫清楚來源；自製的也要寫清楚
是怎麼做的。以下逐項列出，包含授權。

## 一、文字與劇情（全部自製）

| 項目 | 位置 | 來源 |
|---|---|---|
| 主線五章大綱、支線、結局文本 | `docs/STORY.md`、`data/endings.json` | 自製，2026-12-11 定稿 |
| NPC 對話、任務目標 | `data/dialogs/*.json`、`data/quests.json` | 自製，依 STORY.md 撰寫 |
| 道具名稱與說明 | `data/items.json` | 自製 |
| 技能名稱與說明 | `data/skills.json` | 自製 |

未使用任何現成小說、電影、遊戲的劇情或台詞。「Tempo Casing」為本作自創名詞。

## 二、圖片（全部用程式繪製，沒有外部圖庫）

| 項目 | 檔案 | 產生方式 |
|---|---|---|
| 遊戲圖示 | `icon.png`、`icon.ico` | 自製 Python 腳本（PIL）繪製：金鐘、節拍環、紅緞帶、雪花 |
| 啟動畫面 | `boot_splash.png` | 同上，程式繪製漸層夜空與鐘塔剪影 |
| 城鎮、旅店、松林、鐘塔場景 | `scenes/HD2DTown.tscn` 等 | Godot 內建幾何體＋自寫 shader，即時運算，沒有貼圖檔 |
| 角色與敵人 | `scripts/render/`、`scripts/battle/EnemyArt.gd` | 程式即時繪製，沒有外部 sprite |

**沒有使用任何網路圖片、AI 生成圖或商業素材包。** 專案內所有 `.png` 都是自己產生的。

## 三、聲音（全部程式合成）

| 項目 | 位置 | 來源 |
|---|---|---|
| 背景音樂 | `scripts/audio/TrackSynth.gd` | 自製合成器：正弦波諧波相加，每個區域一組和弦進行 |
| 音效（腳步、鐘聲、選項、翻頁） | `scripts/audio/SfxSynth.gd` | 同上，即時合成 |
| 節拍器點擊聲 | `scripts/audio/AudioDirector.gd` | 同上 |

專案內**沒有任何 `.ogg`／`.wav`／`.mp3` 音樂檔**，所有聲音都在執行時算出來，
所以沒有授權問題，也沒有版權音樂。

## 四、字型

| 檔案 | 來源 | 授權 |
|---|---|---|
| `fonts/NotoSansTC-Regular.ttf`（385 KB） | Google Noto Sans TC，經 fontTools 取用 wght=400 的靜態實例，再裁成遊戲實際用到的 1,278 個字 | SIL Open Font License 1.1（`fonts/OFL.txt` 隨附） |
| `fonts/NotoSansTC-Bold.ttf`（385 KB） | 同上，wght=700。已內附但目前的介面沒有用到粗體，保留給之後的強調字 | 同上 |

（兩個字型檔的內部家族名稱仍是 `Noto Sans TC Thin`——這是從可變字型取出單一字重時，
name table 沒有跟著改的緣故，不影響顯示與授權。）

為什麼要內嵌：網頁版沒有系統字型可用，若依賴 `SystemFont`，中文會整片變成編碼數字。
子集只包含遊戲內出現的字，所以檔案小、載入快。**授權允許再散布**，條件是保留 OFL 全文
與不得單獨販售字型，兩點都遵守。

## 五、程式與引擎

| 項目 | 版本 | 授權 |
|---|---|---|
| Godot Engine | 4.6.2-stable | MIT |
| 遊戲程式（GDScript） | — | 自製 |
| fontTools（僅用於製作字型子集，不隨遊戲散布） | 4.62.1 | MIT |
| Pillow（僅用於製作圖示，不隨遊戲散布） | 12.2.0 | HPND |

## 六、資料檔（遊戲內容的唯一依據）

所有遊戲數值都放在純文字 JSON，程式不寫死：

| 檔案 | 內容 |
|---|---|
| `data/quests.json` | 9 個任務（5 主線、4 支線） |
| `data/areas.json` | 5 個區域與重生點 |
| `data/encounters.json` | 13 場戰鬥，含 BPM |
| `data/endings.json` | 2 個結局全文 |
| `data/party.json`、`data/skills.json`、`data/items.json` | 角色、技能、道具 |
| `data/dialogs/` | 各場景對話 |

## 七、外部服務

| 服務 | 用途 | 帳號 |
|---|---|---|
| GitHub Pages | 公開可玩網址 | 本人的 GitHub 帳號（`Einosensokami`） |

沒有使用任何需要付費的雲端服務，也沒有把玩家資料送到任何伺服器；存檔只存在
玩家自己的瀏覽器（IndexedDB）或電腦（`user://saves`）裡。
