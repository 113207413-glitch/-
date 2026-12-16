# 逃出絕命政

政大「數位遊戲與社會」課程專題。這是一款以綜合院館為舞台的校園恐怖視覺小說網頁遊戲。

## 用 GitHub Pages 架設

1. 在 GitHub 建立一個新的 repository（例如 `escape-nccu`），設成 Public。
2. 把這個資料夾裡的**所有檔案**上傳到 repository 的最上層。上傳後，`index.html` 要直接在最外面，不能多包一層資料夾。
   - 網頁上傳：進入 repository → **Add file → Upload files**，把整個資料夾的內容拖進去，再按 **Commit changes**。
   - 一次拖不完（檔案太多或太大）的話，可以分幾次上傳，例如先傳 `index.html`、`README.md`、`.nojekyll`，再一個一個傳 `assets` 底下的子資料夾。
3. 進入 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/(root)**，按 **Save**
4. 等 1～2 分鐘，頁面上方會出現網址，例如 `https://你的帳號.github.io/escape-nccu/`，打開就能玩。

## 結局圖（記得補上）

四張結局圖原本存在 Claude 的網頁裡，搬到 GitHub 時沒辦法一起帶出來。請把四張圖放進 `assets/cg/`，檔名要完全一樣：

| 檔名 | 結局 |
|---|---|
| `HE.png` | 鵬程萬里 |
| `NE.png` | 如夢幻泡影 |
| `BE.png` | 墜入虛空 |
| `RD.png` | Regular Dude |

沒放圖也能玩，結局畫面會直接用黑底顯示。

## 注意

- 存檔、已達成的結局、看過的句子都記在玩家自己的瀏覽器裡，換瀏覽器或清除網站資料就會重來。
- 在 GitHub 版用網址 `#admin` 進後台修改的內容，只會存在那台電腦的瀏覽器裡，不會同步給其他人。要讓所有玩家都看到，必須修改 `index.html` 再重新上傳。
- 檔名和資料夾名稱有分大小寫，請不要改。
