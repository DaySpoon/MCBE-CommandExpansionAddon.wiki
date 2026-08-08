# /interact
エンティティのインタラクト操作を制御します。

## インタラクト(相互作用)とは
ドアやトラップドア、チェストなどの**クリックしたらそのブロック(エンティティ等)が機能するもの**のこと。

インタラクトにはブロック、エンティティ、破壊、設置、アイテム使用、アイテムドロップ、アイテム拾い上げ等を含む。

コマンドから制御することでブロック設置をできなくしたりできる。
## 構文
```/interact [セレクター] [interactType] [利用できるか]```

## interactType一覧
| 引数 | 概要 |
| --- | --- |
| minecraft:break| ブロックの破壊|
| minecraft:place| ブロックの設置 |
| minecraft:attack_entity| エンティティへの攻撃 |
| minecraft:chest_use| チェストの使用 |
| minecraft:interact_block| ブロックへのインタラクト |
| minecraft:interact_entity| エンティティへのインタラクト |
| minecraft:item_drop| アイテムのドロップ |
| minecraft:item_use| アイテムの使用 |
| minecraft:pickup| アイテムの拾い上げ |
| minecraft:healing| 回復 |
| minecraft:chat| チャット |
| minecraft:taming| 飼い慣らし |
| minecraft:explosion| 爆発 |