BVM documentation goes here

## AUK233 note:
>in 4.1:   
2C(0x7D4, shape name[Seems to use cylinder], object, amount[use int], scale[use float], aggressive[0 or 1]);   
in 5:   
2C(0x7D4, point, radius[use float], object, amount[use int], scale[use float], aggressive[0 or 1], delay[use float, 1f = 1s]);   
Maybe I need to make a txt to record the parameter I know.

## zonbi711 note
### メモ書き
GetGameDifficulty 0easy 1normal 2hard 3hdst 4inf<br>
<br>
CreateFriend<br>
Squadがあると部隊<br>
[0] 合流可能かどうか true=可能 false=不可 数値=なにかに従属<br>
[1] 補正値<br>
[2] 隊員の人数 1人ならtrue<br>
[あとのほう] 中身の種類 隊員→隊長の順<br>
<br>
CreateEnemy<br>
SetGenerator0x35? かの者召喚？<br>
[0] わからん<br>
[1] 補正値<br>
[2?] わからん localVar1<br>
[3] 敵の人数 1人ならtrue<br>
<br>
<br>
RAS[ relIndex + 2 ] = 3 → localVar2に3を入れてるっぽい<br>
game->2C(3200, true, greyboss, 0.010000 ) →かの者NPCの補正倍率を定義？NPC定義時はlocalVar1になってる<br>