# textprimitiveコマンドページ
このページではフロートテキストの制御に関わるコマンドを載せています。

フロートテキストはよく外部の鯖にある浮き文字のことです。自在に設定することができますが、一度ワールドを入りなおしたりしてしまうと消えてしまいます。

- 目次
  - [/textprimitive-create](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-create)
  - [/textprimitive-color](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-color)
  - [/textprimitive-location](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-location)
  - [/textprimitive-scale](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-scale)
  - [/textprimitive-attach](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-attach)
  - [/textprimitive-text](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-text)
  - [/textprimitive-remove](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/textprimitive#textprimitive-remove)
# /textprimitive-create
フロートテキストを作成します

## 構文
```
1. /textprimitive-create [表示位置 x y z] [表示テキスト|表示rawtext]
2. /textprimitive-create [表示位置 x y z] [表示テキスト|表示rawtext] [回転 x y z] [スケール] [表示させるプレイヤー] [useRotation] [backfaceVisible] [textBackfaceVisible] 
```

# /textprimitive-color
フロートテキストの色を変更します

## 構文
```
/textprimitive-color [指定位置に存在するフロートテキスト x y z] [RGB] [alpha] [bg_RGB] [bg_alpha] [color_random] [bg_color_random]
```

# /textprimitive-location
指定した地点を基にbotを操作します。

## 構文
```
/textprimitive-location [指定位置に存在するフロートテキスト x y z] [移動先 x y z] [回転 x y z]
```

# /textprimitive-scale
フロートテキストのサイズを変更します

## 構文
```
/textprimitive-scale [指定位置に存在するフロートテキスト x y z] [スケール]
```

# /textprimitive-attach
フロートテキストを追従させます

## 構文
```
/textprimitive-attach [指定位置に存在するフロートテキスト x y z] [追従先のプレイヤー]
```

# /textprimitive-text
フロートテキストの内容を書き換えます

## 構文
```
/textprimitive-attach [指定位置に存在するフロートテキスト x y z] [表示テキスト|表示rawtext]
```

# /textprimitive-remove
フロートテキストを削除します

## 構文
```
1. /textprimitive-remove [指定位置に存在するフロートテキスト x y z]
2. /textprimitive-remove [指定位置に存在するフロートテキスト x y z] [追従中のプレイヤー]
```