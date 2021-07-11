## ログの出力
`logs`ディレクトリを追加してから、以下のコードを追加

```TypeScript
// これらがあるか確認。なかったら書き換える
// import mysql from 'mysql2/promise'; // yarn add mysql2
// const pool = mysql.createPool(config);

interface LogEntry {
    connectionId: number;
    start: number;
    end: number;
    query: string;
    args?: string;
    isFailed?: boolean;
    isTransaction?: boolean;
}
const LOG_FILE_PATH = `./logs/${process.pid}_${new Date().getTime()}.mysql.log`;
try {
  fs.mkdirSync("./logs");
} catch (e) {}

function appendLog(obj: LogEntry) {
    fs.appendFileSync(LOG_FILE_PATH, JSON.stringify(obj) + '\n');
}

function overwritePool() {
    let idCounter = 0;
    const origGetConnection = pool.getConnection.bind(pool);
    pool.getConnection = async (...args) => {
        const conn = await origGetConnection(...args);
        const connectionId = idCounter++;
        const origQuery = conn.query.bind(conn) as any;
        let isTransaction = false;
        (conn as any).query = async (...args: any) => {
            const start = new Date().getTime();
            try {
                const result = await origQuery(...args);
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    query: args[0],
                    args: JSON.stringify(args),
                    start,
                    end,
                    isFailed: false,
                    isTransaction,
                });
                return result;
            } catch (e) {
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    query: args[0],
                    args: JSON.stringify(args),
                    start,
                    end,
                    isFailed: true,
                    isTransaction,
                });
                throw e;
            }
        };

        const origBegin = conn.beginTransaction.bind(conn);
        (conn as any).beginTransaction = (...args: any) => {
            isTransaction = true;
            return origBegin();
        };

        const origCommit = conn.commit.bind(conn);
        (conn as any).commit = async (...args: any) => {
            const start = new Date().getTime();
            isTransaction = false;
            try {
                await origCommit();
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    start,
                    end,
                    query: 'COMMIT',
                    isFailed: false,
                });
            } catch (e) {
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    start,
                    end,
                    query: 'COMMIT',
                    isFailed: true,
                });
            }
        };

        const origRollback = conn.rollback.bind(conn);
        (conn as any).rollback = async (...args: any) => {
            const start = new Date().getTime();
            isTransaction = false;
            try {
                await origRollback();
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    start,
                    end,
                    query: 'ROLLBACK',
                    isFailed: false,
                });
            } catch (e) {
                const end = new Date().getTime();
                appendLog({
                    connectionId,
                    start,
                    end,
                    query: 'ROLLBACK',
                    isFailed: true,
                });
            }
        };
        return conn;
    };
}

overwritePool();
```

## 確認方法
`node-profiling-viewer`を使う