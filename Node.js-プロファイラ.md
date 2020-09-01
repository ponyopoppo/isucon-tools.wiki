## プロファイラをONにして起動する
```
# JavaScript
node --prof app.js

# TypeScript
node -r ts-node/register --prof app.ts
```

## `.log`ファイルを変換する
```
node --prof-process isolate-0x10264e000-v8.log > processed.txt
```