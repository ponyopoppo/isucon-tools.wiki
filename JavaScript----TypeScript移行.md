- ファイル名を`.ts`に変える
- `yarn add @types/node ts-node typescript`

```
{
  "compilerOptions": {
    "target": "ES2018",
    "allowJs": true,
    "noEmit": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "moduleResolution": "node"
  }
}

```

```Shell
node -r ts-node/register/transpile-only src/index.ts
# または
ts-node -T src/index.ts
```