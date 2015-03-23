# blocksの中身
## ファイル構造
現状では、下記のファイルがあります。

### base.js
もともとは、ピン制御を行うためのブロックが定義されていました。
今は、ピン制御をinout.jsに移してますので、ほぼこのファイルは使ってません。

### colour.js
色のブロックが入ってそうです。
全くArduinoと関係がなさそうなので、いじってません。

### grove.js
[Grove](https://www.switch-science.com/catalog/list/145/)という簡単電子工作キットの専用blockが定義されてます。
自分は、Groveを使わないので、いじってません。

### inout.js
ピン制御を行うブロックを定義してます。
- digitalWrite
- digitalRead
- analogWrite
- analogRead
- tone（予めドレミなどの音階をセットしたブロック）
- custom_tone（Tone本来の関数ブロック）
- pulsein

### [involt.js](http://involt.github.io/index.html)
HTMLでarduinoのピン制御ができるChromeの拡張があったので、思わず追加しました。
- involt_directmode
- involt_chromereceive
- involt_sendvalue
- involt_receivevalue

一応、involtで定義されているArduinoコードは移植しました。
HTMLとの連動は、ちょこっと試しただけなので、これから吟味していきたいと思ってます。

### 今日はここまでにしときます。
