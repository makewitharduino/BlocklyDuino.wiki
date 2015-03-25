# ブロックの作成方法

## ブロックのひな形作成
[Block Factory](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html)を使って、ほしいブロックのひな形を作成する。

- Language Code

  作成したLanguage Codeは、blocksフォルダ内のjsファイルに追加する。

- Generate Stub

  作成したGenerate Stubは、generators/arduinoフォルダ内のjsファイルに追加する。

## ビルド
### Closure-libraryの追加
BloclyDuinoの直下に、[Closure-library](https://github.com/google/closure-library)を追加する。

### build.pyの実行
`python build.py`を実行することで、下記のファイルが生成される。

- arduino_compressed.js
- blockly_compressed.js
- blockly_uncompressed.js
- blocks_compressed.js
- msg/js/*.js
