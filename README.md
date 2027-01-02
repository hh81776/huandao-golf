# 聯誼18洞

以台灣各地高爾夫球場為場景的網頁高爾夫遊戲，台灣球場十八洞（標準桿 72）、精選九洞（標準桿 37），再加球場列表：37 座台灣球場分北、中、南、東，自己挑來打，共 51 洞。

**線上玩：<https://hh81776.github.io/huandao-golf/>**

**English version（英文版）: <https://hh81776.github.io/huandao-golf/en/>**

**한국어 버전（韓文版）: <https://hh81776.github.io/huandao-golf/ko/>**

**Versi Bahasa Melayu（馬來文版）: <https://hh81776.github.io/huandao-golf/ms/>**

**Nederlandse versie（荷蘭文版）: <https://hh81776.github.io/huandao-golf/nl/>**

**เล่นเวอร์ชันภาษาไทย（泰文版）: <https://hh81776.github.io/huandao-golf/th/>**

**日本語版（日文版）: <https://hh81776.github.io/huandao-golf/ja/>**

**Versi Bahasa Indonesia（印尼文版）: <https://hh81776.github.io/huandao-golf/id/>**

**Bản tiếng Việt（越南文版）: <https://hh81776.github.io/huandao-golf/vi/>**

統帥的洞：第 1、2、6 洞和舊第 5 洞（代表洞）。第 1 洞形狀依衛星空照量得，第 2、6 洞依球道攻略影片。舊第 5 洞依文字介紹。

精選九洞：美麗華西 9、14，東華 7、12，棕梠湖 14、12，大崗山 14、16、夜間 19。

列表的其他洞：揚昇 10、北海 3、老爺關西 18、寶山 8、全國花園、南寶 B1、嘉南 15、信誼 6、福爾摩莎第一收尾洞、新豐西 1。寶山、全國花園、福爾摩莎第一的碼數為遊戲設定。

2027 年加入的 10 座：國華 3、林口 17、長庚中 7、桃園東 1（標準桿 6、756 碼）、福爾摩莎楊梅 18、霧峰 3、彰化 18、台豐 17、觀音山 14、礁溪 15。特色依觀光署、各球場網站、環球高爾夫與新聞資料；沒有文獻的尺寸與左右位置為遊戲設計，台豐碼數為遊戲設定，礁溪 230 碼縮為 208 碼。

## 泰國球場

選單切到「泰國」，或直接開 <https://hh81776.github.io/huandao-golf/#thailand>（泰文版：<https://hh81776.github.io/huandao-golf/th/#thailand>）。第一座是曼谷西邊的 RG 薩拉雅（The Royal Gems Golf & Sports Club），18 洞、標準桿 72。球道走向與編號依官網配置圖，碼數依計分卡，湖、沙坑和果嶺位置參考衛星空照描繪；高低起伏、樹木和果嶺坡度為遊戲設計。

「球場列表」另有曼谷周邊 5 座球場，每座 3 個代表球洞，可連打 3 洞或單打一洞：

| 球場 | 位置 | 球洞 |
| --- | --- | --- |
| Alpine Golf & Sports Club | 巴吞他尼 | 3、7、11 |
| Thai Country Club | 北柳 | 6、13、17 |
| Nikanti Golf Club | 佛統 | 2、3、6 |
| Riverdale Golf Club | 巴吞他尼 | 8、13、17 |
| Thana City Country Club | 北欖 | 13、14、18 |

這些球洞的特色依球場介紹與球評文章；地形、樹木和沒有資料的尺寸為遊戲設計，與各球場無關。

## 怎麼玩

用瀏覽器打開 `index.html`（需要網路，且 `assets.js` 要放在同一個資料夾）。

- 可選個人或對戰、男球友（藍 tee）或女球友（紅 tee）
- 可調天色、溫度、難度、OK 圈
- 按三次揮桿：開始、定力道、擊球（難度「輕鬆」只按前兩次）；力道到頂會往回走，等按下才下桿；左右拖曳畫面瞄準
- 可自行調整球位和握把位置，會影響飛行角度
- 可調揮桿速度（40% 到 160%），只影響節奏快慢，不影響距離
- 推桿時顯示果嶺 Stimp 值，可選球場預設或 8 到 12，數字越大球滾越遠
- 果嶺上有坡度箭頭和百分比，箭頭指向下坡
- 短桿可打切滾球：球位靠後腳、握把靠前腿，球飛得低、滾得遠
- 每次揮桿有 10% 機率失誤：打厚、釋放過早（往左）、釋放過慢（往右），推桿除外

## 檔案

| 檔案 | 內容 |
|---|---|
| `index.html` | 遊戲主程式 |
| `th/index.html` | 泰文版（圖片與中文版共用） |
| `ja/index.html` | 日文版（圖片與中文版共用） |
| `id/index.html` | 印尼文版（圖片與中文版共用） |
| `vi/index.html` | 越南文版（圖片與中文版共用） |
| `en/index.html` | 英文版（圖片與中文版共用） |
| `ko/index.html` | 韓文版（圖片與中文版共用） |
| `ms/index.html` | 馬來文版（圖片與中文版共用） |
| `nl/index.html` | 荷蘭文版（圖片與中文版共用） |
| `assets.js` | 人物、樹木、草地等圖片 |

使用 three.js 0.147 和 Google Fonts，皆由網路載入。

## 說明

球場特色參考交通部觀光署介紹；台北、東華、大崗山參考官網球道攻略，棕梠湖參考 Kimigolf，新增十洞參考觀光署、今周刊與 Kimigolf，部分碼數參考 ShotNavi 與 GolfPass。地形為遊戲設計，非實測，與各球場無合作關係。
