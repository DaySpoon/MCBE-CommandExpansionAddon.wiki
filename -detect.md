# /detectコマンドの使い方
/detectコマンドはエンティティの動き・情報を検知し、スコアボード(detect:[検知の種類])に出力します。

## 構文

```/detect [セレクター] [指定する検知]```

## 検知内容リスト

| パラメーター | 概要 | 補足 |
| --- | --- | --- |
| sneak| スニークしているか |
| swim| 泳いでいるか |
| climb| 登っているか(梯子やツタ) |
| sprint| 走っているか |
| ground| 地面に着いているか |
| inwater| 水の中にいるか |
| fall| 落下中か |
| health| 体力 | 体力数 |
| fly| 飛行中か |
| glide| 滑空中か |
| jump| ジャンプしているか |
| emote| エモートしているか |
| valid| 存在しているか |
| input_jump| ジャンプボタンが入力中か |
| input_sneak| スニークボタンが入力中か |
| device| デバイスの種類 | ```デスクトップ = 0``` ```モバイル = 1``` ```コンソール = 2``` |
| max_render_distance| 最大描画距離 |
| memory_tier| メモリの優先度 |
| graphics_mode| グラフィックモード |
| slot| 選択中のスロット番号 |
| location| 現在いる座標(x,y,z)|それぞれのスコアボード(`detect:x`)|
| command_permission_level|コマンド権限レベル|
| player_permission_level|プレイヤー権限レベル|
| dimension|現在いるディメンション|
| total_exp|総経験値数|
| total_level|総レベル数|
| light|現在いる座標での光源レベル|