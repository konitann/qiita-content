# Qiita 記事管理
qiita-cliとGithub Actionsを使ったQiitaの管理を行う

## 新規記事の公開手順
### 1.リモートリポジトリを取得
```bash
git pull
```
※既存記事の更新でも
### 2.新しい記事を作成
```
npx qiita new <ファイル名>
```
### 3.記事を書く
public/<ファイル名>.mdからメタデータと本文を書く
### 4.ローカルでプレビュー
```bash
npx qiita preview
```
起動後、`http://localhost:8888`にアクセス
### 5.push
/Qiitaから
```bash
npx qiita publish <.md抜きのファイル名>
```