## 導入
```
yarn add @ponyopoppo/node-stop-watch
```

## 使用例
```TypeScript
const sw = new StopWatch('hogehoge');
// ...
sw.record('comment');
// ...
sw.record('hoge');
// ...
sw.end();


fastify.get('/stopwatch', (req, res) => {
    res.type('text/html').send(StopWatch.renderResult());
});
```