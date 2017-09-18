"Arakawa Template"を使用してHTMLコードを記述する際は、以下の2点を守って下さい。

### 1.追加のCSSは"Arakawa Template"の後に定義する
"Arakawa Template"は追加のCSSコードでデザインや機能を拡張できますが、その際は必ず「ArakawaTemplate.css」の後に定義して下さい。  
以下は実装例です。
    
    <link rel="stylesheet" href="css/ArakawaTemplate.css">
    <link rel="stylesheet" href="css/追加のCSSファイル.css">

### 2.ビューポートを定義する
"Arakawa Template"はレスポンシブデザインに対応しています。必ずビューポートを定義して下さい。  
以下は実装例です。

    <meta name="viewport" content="width=device-width,initial-scale=1">