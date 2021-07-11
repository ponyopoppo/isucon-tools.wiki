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

## または、`/etc/systemd/system/XXXXX.nodejs.service`を変更する
```
ExecStart = /home/isucon/XXXXX/webapp/nodejs/node_modules/.bin/0x -- node -r ts-node/register/transpile-only index.ts
```

## ローカルで`isucon-tools/node-profiling-viewer`を起動
プロファイラモードで起動したプロセスを停止させてから、URLとログがあるパスを入力