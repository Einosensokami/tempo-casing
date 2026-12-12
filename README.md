# Tempo Casing: 平安夜

一款短篇聖誕 RPG。所有指令都落在拍子上。

**線上遊玩：** https://einosensokami.github.io/tempo-casing/

## 這個 repo 是什麼

`game/` 是 Godot 4.6.2 匯出的網頁版（HTML5）。根目錄的 `index.html` 只是把它包成
16:9、手機橫向的外框。遊戲原始碼在另一個 repo，這裡只放可直接玩的成品。

## 操作

| 場合 | 按鍵 |
|---|---|
| 標題／選單 | 方向鍵選擇，Enter 確認 |
| 探索 | 方向鍵移動，空白鍵交談／進門 |
| 戰鬥選指令 | 方向鍵選，空白鍵確認 |
| 戰鬥踩拍 | 外圈合攏到內圈那一刻按空白鍵 |

## 技術備註

- 使用 Godot 的 `gl_compatibility` 渲染器以支援瀏覽器 WebGL2。
- 字型內嵌 Noto Sans TC 子集（SIL Open Font License 1.1），只含遊戲實際用到的字，
  因此不依賴使用者系統字型，任何裝置都不會掉字。
- 存檔存在瀏覽器的 IndexedDB，換裝置或清除網站資料就會消失。

## 授權

字型為 SIL Open Font License 1.1，見 `game/` 匯出內容隨附的 Godot 授權說明。
遊戲本身為個人作業作品。
