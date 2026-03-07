# /motion
エンティティに力積を適用します

## ベクトル(例)
あるエンティティを座標O```(0,0,0)```から座標P(10,10,10)に飛ばすことを考える

この時のOPベクトルの成分表示は
```math
\begin{align}
\vec{OP} &= (P_x - O_x, P_y - O_y, P_z - O_z)\
&= (10 - 0, 10 - 0, 10 - 0)\
&= (10, 10, 10)
\end{align}
```
OPベクトルの成分表示が(10,10,10)より、
```
/execute as ... run motion @s set 10 10 10
```
で求まるが、誤差が凄すぎるのであまり意味はない
## 構文
```
1. /motion [セレクター] [set|rotation] [x成分] [y成分] [z成分]
2. /motion [セレクター] pos [x座標] [y座標] [z座標]
3. /motion [セレクター] direction [x成分] [y成分] [z成分] [対象のエンティティセレクター]
4. /motion [セレクター] view_direction [x成分] [y成分] [z成分] [対象のエンティティセレクター]
```

## 例
- 無下限バリア
```
/execute as @a[tag=gojo] at @s run motion @e[r=6,rm=1,tag=!gojo] view_direction 1 1 1 @s 
```