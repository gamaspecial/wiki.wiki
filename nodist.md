## nodistあれこれ

バージョン確認
```
nodist -v
```

インストール可能なバージョン確認
```
nodist dist
```

指定バージョンをインストール
```
nodist + 14.16.0
```

インストール済み一覧
```
nodist
```

バージョン設定
```
nodist global 14.16.0 <- 全体
nodist local 14.16.0 <- 個別
```

npmバージョン確認
```
npm -v
```

[Node.jsリリース一覧](https://nodejs.org/ja/download/releases/)
から対応するnpmの確認
古かったら↓
```
nodist npm 6.14.11
```

npxインストール
※nodistでインストールすると使えないことがあるらしいのでないときはいれる
```
npm i npx -g
```