## `0x`をインストール
```
npm i --save 0x
```

## package.jsonを変更する
```
"start:prof": "0x -- node -r ts-node/register app.ts",
```

## プロファイラモードで起動する
```
npm run start:prof
```

## ローカルで`isucon-tools/node-profiling-viewer`を起動
URLとログがあるパスを入力