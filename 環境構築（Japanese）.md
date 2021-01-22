### 1. node.jsのインストール

[node-brew](https://formulae.brew.sh/formula/node)を利用（[home-brew](https://brew.sh)を事前にインストールしている必要があります）<br>
or<br>
[node.js](https://nodejs.org/en/)本体をホームページからインストール。

### 2. パッケージのインストール
プロジェクトのディレクトリで実行。
```shell
$ npm install
```

### 3. Vercel-CLIのインストール
[Vercel](https://vercel.com)アカウントを事前に作成しておく必要があります。
```shell
$ npm i -g vercel
$ vercel --version
$ vercel login
```

### 4. Vercelのセットアップ
プロジェクトのディレクトリで実行。
```
$ vercel
```

### 5. プロジェクトのビルドとデプロイ
ローカルで動作確認（[http://localhost:3000](http://localhost:3000)）
```
$ vercel dev
```
任意のドメインにデプロイ（サイトの公開）
```
$ vercel --prod
```

### 参考リンク：
[Vercel - Create a Next.js App and Deploy with Vercel CLI](https://www.youtube.com/watch?v=4DbNUJ-9_U4)<br>
[GraphCMS Live | Deploying a blog to Vercel in 5 minutes](https://www.youtube.com/watch?v=UCaKt6ljno0)