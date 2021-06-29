[ここ](https://github.com/nodejs/node-addon-examples)にサンプルがたくさんある。

## 事前準備
1. `binding.gyp`を、package.jsonと同じ階層に作る
```javascript
{
  "targets": [
    {
      "target_name": "addon",
      "sources": [ "cpp/addon.cc" ],
      "include_dirs": [
        "<!@(node -p \"require('node-addon-api').include\")"
      ],
      'xcode_settings': {
        'GCC_ENABLE_CPP_EXCEPTIONS': 'YES',
        'CLANG_CXX_LIBRARY': 'libc++',
        'MACOSX_DEPLOYMENT_TARGET': '10.7',
      },
      'msvs_settings': {
        'VCCLCompilerTool': { 'ExceptionHandling': 1 },
      },
    },
  ],
}
```
2. `cpp/addon.cc`を作成する
```C++
#include <napi.h>

using namespace std;
using namespace Napi;

Object Init(Env env, Object exports) {
    return exports;
}

NODE_API_MODULE(addon, Init)
```
3. `node-addon-api`をインストール
```sh
yarn add node-addon-api
```
4. `.gitignore`に、`build/`を追加

## 使用例
```C++
// cpp/addon.cc
#include <napi.h>

using namespace std;
using namespace Napi;

Value Add(const CallbackInfo& info) {
    Env env = info.Env();
    double arg0 = info[0].As<Number>().DoubleValue();
    double arg1 = info[1].As<Number>().DoubleValue();
    return Number::New(env, arg0 + arg1);
}

Object Init(Env env, Object exports) {
    exports.Set(String::New(env, "add"), Function::New(env, Add));
    return exports;
}

NODE_API_MODULE(addon, Init)
```
```TypeScript
//@ts-ignore
import addon from './build/Release/addon';
console.log(addon.add(1, 2));
```

## ライブラリ
### u16string -> string
```C++
#include <locale>
#include <codecvt>

wstring_convert<codecvt_utf8<char16_t>, char16_t> converter("", u16string());

inline string ToString(const u16string& s) {
    try {
        return converter.to_bytes(s);
    }
    catch (...) {
        return "FAILED TO CONVERT";
    }
}

inline string ToString(const char16_t& c) {
    return ToString(u16string() + c);
}
```
### utf8の文字数カウント・添字変換
```C++
    int len = 0;
    int char_size = 0;
    vector<int> u8index(text.size() + 1);
    int pos;
    for (pos = 0; pos < text.size(); pos += char_size) {
        unsigned int lead = (unsigned char)text[pos];
        if (lead < 0x80) {
            char_size = 1;
        }
        else if (lead < 0xE0) {
            char_size = 2;
        }
        else if (lead < 0xF0) {
            char_size = 3;
        }
        else {
            char_size = 2;
        }
        u8index[pos] = len;
        len += 1;
    }
    u8index[pos] = len;
```