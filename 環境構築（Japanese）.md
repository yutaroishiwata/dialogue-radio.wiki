### 1. ローカル環境にnode.jsをインストール

[node-brew](https://formulae.brew.sh/formula/node)を利用（[home-brew](https://brew.sh)を事前にインストールしている必要があります）
```shell
$ brew install nodebrew
$ nodebrew -v
$ echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.zshrc #bashを利用している場合は~/.bashrcで実行
$ nodebrew ls-remote
$ nodebrew install-binary <THE-VERSION-YOU-WANT>
```
or<br>
[node.js](https://nodejs.org/en/)本体をホームページからインストール

### 2. Vercel-CLIのインストールとVercelのセットアップ
[Vercel](https://vercel.com)アカウントを事前に作成しておく必要があります
```shell
$ npm i -g vercel
$ vercel --version
$ vercel login
```

### 3. パッケージのインストール
当該ディレクトリに移動して実行
```shell
$ npm install
```
