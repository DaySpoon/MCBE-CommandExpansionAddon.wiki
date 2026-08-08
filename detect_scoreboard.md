# その他のスコアボード検知一覧
こちらのスコアボード検知は検知した瞬間のみ発火するものも含まれています。

こちらのスコアボード検知は自身でスコアボードオブジェクトを追加しないと機能しません。
## 例
```
/scoreboard objectives add detect:place
/execute as @a[scores={detect:place=1}] at @s run tell @s ブロックを設置
```

## 検知
- 検知は一部を除いて基本0か1かで判別します。
  - 0はfalse
  - 1はtrue

| スコアボードID| 概要 | 補足 |
| --- | --- | --- |
| detect:login| ワールドに参加したときに検知します |
| detect:spawn| スポーンしたときに検知します |
| detect:chat| チャットでメッセージを送った時に検知します |
| detect:keys| WASD,Jump,Sneakいずれかのキーを押したときに検知します |スコアの値は`2000000`で管理。一番左の0から順に`W`,`A`,`S`,`D`,`Jump`,`Sneak`|
| detect:swing| 腕を振った時に検知します |
| detect:item_drop|アイテムをドロップしたときに検知します |
| detect:chest_use|チェストを使った時に検知します |
| detect:pickup|アイテムを拾った時に検知します |
| detect:item_use|アイテムを使用したときに検知します |
| detect:attack_entity|エンティティを攻撃したときに検知します |
| detect:break|ブロックを破壊したときに検知します |
| detect:place|ブロックを設置したときに検知します |
| detect:interact_block|ブロックにインタラクトしたときに検知します |
| detect:interact_entity|エンティティにインタラクトしたときに検知します |
| detect:dead|死んだときに検知します(プレイヤーのみ) |
| detect:kill|倒したときに検知します(プレイヤーのみ) |
| detect:entity_kill|倒したときに検知します(エンティティ含む) |
| detect:weather|天候が変わった時に検知します |`晴れ: previous = 0 または new = 0` `雨: previous = 1 または new = 1` `雷雨: previous = 2 または new = 2`|
| detect:input_jump_pressed|ジャンプボタンの押し始めに検知 |
| detect:input_jump_released|ジャンプボタンの離し始めに検知 |
| detect:input_sneak_pressed|スニークボタンの押し始めに検知 |
| detect:input_sneak_released|スニークボタンの離し始めに検知 |
| detect:getoff|乗るのを止めたときに検知 |
| detect:getoff_entity|乗り物側を検知 |
| detect:ride|乗ったときに検知 |
| detect:ride_entity|乗り物側を検知 |
| detect:xp_change|経験値数が変動したときに検知 |
| detect:xp_change_num|経験値数が変動したときに検知 | 変動数をスコアに代入します
| detect:fishing| 釣りをしたときに検知 |
| detect:fishing_result| 釣りが成功したか検知 |
| detect:fishing_item| 釣られたアイテム側を検知 | `成功 = 1` `失敗 = 0` `デフォルト = -1`
| detect:healing| 回復したエンティティを検知 |
| detect:cancel_breaking_block| ブロックの破壊を途中で止めたときに検知 |
| detect:block_container_closed| ブロックのコンテナを閉じたときに検知 |
| detect:block_container_opened| ブロックのコンテナを開いたときに検知 |
| detect:entity_container_closed| エンティティのコンテナを閉じたときに検知　|
| detect:entity_container_closed_entity| コンテナが閉じられたときに検知 |
| detect:entity_container_opened| コンテナを開けたときに検知 |
| detect:entity_container_opened_entity| コンテナが開けられたときに検知 |
| detect:taming| 飼い慣らしたときに検知 |
| detect:tamed_entity| 飼い慣らされたときに検知 |
| detect:explosion| 爆発したときに検知 |
| detect:start_breaking_block
| detect:
| detect:
| detect: