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
  - [/disconnect](https://github.com/DaySpoon/MCBE-CommandExpansionAddon/wiki/bot#disconnect)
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
2. /bot-start [セレクター(bot)] fly
3. /bot-start [セレクター(bot)] glide
4. /bot-start [セレクター(bot)] jump
5. /bot-start [セレクター(bot)] sneak
6. /bot-start [セレクター(bot)] swim
7. /bot-start [セレクター(bot)] interact
8. /bot-start [セレクター(bot)] respawn
9. /bot-start [セレクター(bot)] use_item_in_slot [使用するスロット]
10. /bot-start [セレクター(bot)] use_item_in_slot_on_block [使用するスロット] [ブロック座標 x y z]
```

# /bot-stop
botの操作をstopします。

## 構文
```
1. /bot-stop [セレクター(bot)] build
2. /bot-stop [セレクター(bot)] flying
3. /bot-stop [セレクター(bot)] gliding
4. /bot-stop [セレクター(bot)] sneaking
5. /bot-stop [セレクター(bot)] swimming
6. /bot-stop [セレクター(bot)] interacting
7. /bot-stop [セレクター(bot)] moving
8. /bot-stop [セレクター(bot)] breaking_block
9. /bot-start [セレクター(bot)] using_item
```

# /bot-give
botにアイテムを与えます

## 構文
```
/bot-give [セレクター(bot)] [スロット] [アイテム] [個数]
```

# /bot-chat
botを発言させます

## 構文
```
/bot-chat [セレクター(bot)] [テキスト]
```

# /disconnect
- [[disconnect]]コマンド参照