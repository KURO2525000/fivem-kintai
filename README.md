# FiveM 勤怠管理（GitHub Pages版）

## 公開方法
1. GitHubで新しいリポジトリを作成（例: `fivem-kintai`）。Publicを選択。
2. このフォルダ内の `index.html` と `README.md` をアップロード。
3. リポジトリの Settings → Pages を開く。
4. Build and deployment: Deploy from a branch
5. Branch: `main`、Folder: `/ (root)` を選択して Save。
6. 数分後に表示される Pages URL を開く。

## データについて
- 勤怠データは利用者のブラウザ内（localStorage）に保存されます。
- Google Apps Scriptやスプレッドシートへの通信はありません。
- 別端末との同期、共有管理画面、中央管理者による閲覧はありません。
- ブラウザのデータを消すと保存データも消えるため、CSV出力を定期的に行ってください。
