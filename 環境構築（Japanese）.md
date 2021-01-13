### 1. ローカル環境にnode.jsをインストール

[node-brew](https://formulae.brew.sh/formula/node)を利用（[home-brew](https://brew.sh)を事前にインストールしている必要があります）
```shell
$ brew install nodebrew
$ nodebrew -v
$ echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.zshrc
$ nodebrew ls-remote
$ nodebrew install-binary <THE-VERSION-YOU-WANT>
```
or<br>
[node.js](https://nodejs.org/en/)本体をホームページからインストール

### 2. Vercel CLIのインストール
```shell
$ npm i -g vercel
```

### 3. パッケージのインストール
作業ディレクトリで実行
```shell
$ npm install
```
