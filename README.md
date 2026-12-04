# VocaTale

托福單字轉故事學習網站。使用純 HTML、CSS、JavaScript ES Modules，登入與雲端資料採 Firebase Authentication + Cloud Firestore。

## 網站

GitHub Pages 目前已由 `main` 分支根目錄發佈，網站網址為：

<https://brianchen989.github.io/VocToStory/>

Firebase 設定尚未填入前，Google 登入會停用；可按「本機預覽」查看前端介面。預覽資料只存在目前瀏覽器，不會跨裝置同步。

## 本機啟動

```powershell
py -m http.server 4173
```

瀏覽 <http://localhost:4173>。設定 Firebase 的步驟、Firestore Rules 部署方式及本機資料匯入說明，請參閱 [README-FIREBASE.md](README-FIREBASE.md)。

## GitHub Pages 部署

推送新版本至 `main` 後，既有 GitHub Pages 部署會自動更新純靜態網站。若 repository 的 Pages 發佈來源日後有變動，請到 **Settings → Pages → Build and deployment** 確認來源仍為 `main` 分支根目錄。
