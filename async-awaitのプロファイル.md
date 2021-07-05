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
import * as express from 'express';
enableProfiler(__dirname);

const sleep = async (ms: number) =>
    new Promise<void>((resolve) => setTimeout(resolve, ms));

async function main() {
    await sleep(100);
    await sleep(300);
}

const app = express();

app.get('/heavy', async (_req, res) => {
    await main();
    res.send({ ok: true });
});

app.get('/profiletable', (_req, res) => {
    res.send(getResultTable({ newRootDir: '.' }));
});

app.get('/annotations', (_req, res) => {
    res.send(getResultForAnnotation({ newRootDir: '.' }));
});

const PORT = 3011;
app.listen(PORT, () => {
    console.log(`Run following commands:

    curl localhost:${PORT}/heavy
    curl localhost:${PORT}/profiletable
    curl localhost:${PORT}/annotations > annotations
    `);
});
```
### 出力
```shell
┌──────────────────┬───────┬──────┬───────┬──────┬─────┬─────┐
│ position         │ name  │ sum  │ count │ mean │ p95 │ p99 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:19:19 │ ()    │ 1230 │ 3     │ 410  │ 413 │ 413 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:20:11 │ ()    │ 1226 │ 3     │ 408  │ 411 │ 411 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:12:20 │ main  │ 1223 │ 3     │ 407  │ 409 │ 409 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:14:11 │ main  │ 912  │ 3     │ 304  │ 305 │ 305 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:13:11 │ main  │ 308  │ 3     │ 102  │ 104 │ 104 │
├──────────────────┼───────┼──────┼───────┼──────┼─────┼─────┤
│ ./index.ts:9:15  │ sleep │ 2    │ 6     │ 0    │ 0   │ 0   │
└──────────────────┴───────┴──────┴───────┴──────┴─────┴─────┘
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
