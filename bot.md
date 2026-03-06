# bot制御コマンドページ
このページではbotの制御に関わるコマンドを載せています。

botはプレイヤーと同等の扱いで、コマンドから様々な動きをさせることができます。

- 目次
  - [/bot](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot)
  - [/bot-move](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-move)
  - [/bot-location](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-location)
  - [/bot-target](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-target)
  - [/bot-start](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-start)
  - [/bot-stop](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-stop)
  - [/bot-give](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-give)
  - [/bot-chat](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#bot-chat)
# /bot
botを呼び出します。

## 構文
```
/bot [召喚位置] [名前] [ゲームモード] [自動的にリスポーンするか]
```

# /bot-move
botを動かします。

## 構文
```
/bot-move [セレクター(bot)] [move|move_relative] [x方向] [y方向]
```

# /bot-location
指定した地点を基にbotを操作します。

## 構文
```
1. /bot-location [セレクター(bot)] break_block [ブロック座標 x y z]
2. /bot-location [セレクター(bot)] interact_block [ブロック座標 x y z]
3. /bot-location [セレクター(bot)] lookat_block [ブロック座標 x y z]
4. /bot-location [セレクター(bot)] move_to_block [ブロック座標 x y z]
5. /bot-location [セレクター(bot)] move_to_location [座標 x y z]
6. /bot-location [セレクター(bot)] navigate_to_block [ブロック座標 x y z]
7. /bot-location [セレクター(bot)] navigate_to_location [座標 x y z]
8. /bot-location [セレクター(bot)] navigate_to_locations [座標1 x y z] [座標2 x y z] [座標3 x y z] [座標4 x y z] [座標5 x y z]
```

# /bot-target
指定したエンティティを基にbotを操作します。

## 構文
```
1. /bot-target [セレクター(bot)] attack_entity [別のセレクター]
2. /bot-target [セレクター(bot)] interact_entity [別のセレクター]
3. /bot-target [セレクター(bot)] lookat_entity [別のセレクター]
4. /bot-target [セレクター(bot)] navigate_to_entity [別のセレクター]
```

# /bot-start
botのその他操作を開始します。

## 構文
```
1. /bot-start [セレクター(bot)] build [使用するスロット]
1. /bot-start [セレクター(bot)] build [使用するスロット]
1. /bot-start [セレクター(bot)] build [使用するスロット]
1. /bot-start [セレクター(bot)] build [使用するスロット]
```

# /bot-stop
botの操作をstopします。

## 構文
```
/bot-stop [セレクター(bot)] [move|move_relative] [x方向] [y方向]
```

# /bot-give
botにアイテムを与えます

## 構文
```
/bot-give [セレクター(bot)] [move|move_relative] [x方向] [y方向]
```

# /bot-chat
botを発言させます

## 構文
```
/bot-chat [セレクター(bot)] [move|move_relative] [x方向] [y方向]
```