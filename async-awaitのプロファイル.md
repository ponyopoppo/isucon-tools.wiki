## インストール
リポジトリ：https://github.com/ponyopoppo/async-profiler
```shell
yarn add async-profiler
```
## 使用例
`tsconfig.json`に必要なものを追加する。`target`, `lib`, `sourceMap`に注意。
```JSON
{
    "compilerOptions": {
        "baseUrl": ".",
        "outDir": "dist",
        "module": "commonjs",
        "target": "es2017",
        "lib": ["es2017"],
        "sourceMap": true,
        "moduleResolution": "node"
    },
    "include": ["index.ts"]
}
```
```TypeScript
import {
    enableProfiler,
    getResultForAnnotation,
    getResultTable,
} from 'async-profiler';
import * as fs from 'fs';
enableProfiler('/');

const sleep = async (ms: number) =>
    new Promise<void>((resolve) => setTimeout(resolve, ms));

async function main() {
    await sleep(100);
}

main().then(async () => {
    await main();
    console.log(getResultTable());
    fs.writeFileSync('annotations', getResultForAnnotation());
});
```
### 出力
```shell
┌─────────────────────────────────────────┬───────┬─────┬───────┬──────┬─────┬─────┐
│ position                                │ name  │ sum │ count │ mean │ p95 │ p99 │
├─────────────────────────────────────────┼───────┼─────┼───────┼──────┼─────┼─────┤
│ /Users/shunta/tmp/tmptmp/index.ts:12:20 │ main  │ 211 │ 2     │ 105  │ 106 │ 106 │
├─────────────────────────────────────────┼───────┼─────┼───────┼──────┼─────┼─────┤
│ /Users/shunta/tmp/tmptmp/index.ts:13:11 │ main  │ 209 │ 2     │ 104  │ 105 │ 105 │
├─────────────────────────────────────────┼───────┼─────┼───────┼──────┼─────┼─────┤
│ /Users/shunta/tmp/tmptmp/index.ts:17:11 │ ()    │ 105 │ 1     │ 105  │ 105 │ 105 │
├─────────────────────────────────────────┼───────┼─────┼───────┼──────┼─────┼─────┤
│ /Users/shunta/tmp/tmptmp/index.ts:9:15  │ sleep │ 1   │ 2     │ 0    │ 1   │ 1   │
└─────────────────────────────────────────┴───────┴─────┴───────┴──────┴─────┴─────┘
```

## VSCode extensionを使う
### インストール
https://github.com/ponyopoppo/vscode-custom-annotator
```shell
cd ~
git clone git@github.com:ponyopoppo/vscode-custom-annotator.git
cd vscode-custom-annotator
yarn && yarn package
code --install-extension vscode-custom-annotator-0.0.1.vsix
```

### 使い方
`Ctrl-CMD-P` -> `custom-annotator: Load file`で、生成された`annotations`ファイルを指定する。
