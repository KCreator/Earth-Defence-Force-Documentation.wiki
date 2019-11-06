sgo documentation goes here

## zonbi711 note
### メモ書き
Ammo[0] 星5値  
Ammo[1] ？→data display type  
Ammo[2] ？→savedata position  
Ammo[3] ★の星値(5以上？)&存在する星の数-1  
Ammo[4] 星0での悪化割合 減少で悪化なら[0]に-、増加で悪化なら[0]に+する  
Ammo[5] 星変動係数  
AmmoDamageReduce[0] 最低威力割合 1.0なら減衰なし  
AmmoDamageReduce[1] 減衰係数  
  
AmmoAlive 弾丸寿命  
AmmoCount 弾数  
AmmoDamage ダメージ  
AmmoExplosion 爆破範囲  
AmmoSpeed 弾速  
ReloadTime　リロード  
FireCount 同時発射数  
FireInterval 連射速度  
ExtPrams 振り速度？  
FireAccuracy 精度  
  
LockonAngle ロック範囲？ ではなさそう  
LockonFailedTime 途中でロックが外れたときの猶予？  
LockonHoldTime ロック後の保持時間？  
LockonRange ロック距離  
LockonTime ロック時間  
  
  
  
game_object_drop_item ドロップアイテム数  
  
  
精度星5  
モンスーンM3 B- 0.07  
ゴリアスZD A 0.01  
  
  
プロミM1 ロック距離 星0悪化0.6 係数0.9  
プロミM1 ロック時間 星0悪化0.9 係数1.5 570 300  
### ロケラン弾速について(推測)
      "type": "float",
      "name": "AmmoSpeed",
      "value": 0.20000000298023224 //点火前弾速
    },
    {
      "type": "ptr",
      "name": "Ammo_CustomParameter",
      "value": [
        {
          "type": "int",
          "value": 0
        },
        {
          "type": "int",
          "value": 1
        },
        {
          "type": "int",
          "value": 100
        },
        {
          "type": "ptr",
          "value": [
            {
              "type": "float",
              "value": 0
            },
            {
              "type": "float",
              "value": 0
            },
            {
              "type": "float",
              "value": -0.05000000074505806
            }
          ]
        },
        {
          "type": "float",
          "value": 0.07999999821186066 //点火後の加速度
        },
        {
          "type": "float",
          "value": 0
        },
        {
          "type": "float",
          "value": 8 //点火後の最高速度
        },
        {
          "type": "ptr",
          "value": [
            {
              "type": "int",
              "value": 15 //点火までの時間
            },
            {
              "type": "float",
              "value": 0.949999988079071
            }
          ]
        },
        {
          "type": "int",
          "value": 0
        },
        {
          "type": "int",
          "value": 0
        },
        {
          "type": "ptr",
          "value": null
        },
        {
          "type": "ptr",
          "value": [
            {
              "type": "int",
              "value": 0
            },
            {
              "type": "string",
              "value": "weapon_Ranger_ML_go_Medium"
            },
            {
              "type": "float",
              "value": 0.4000000059604645
            },
            {
              "type": "float",
              "value": 0.6674200296401978
            },
            {
              "type": "float",
              "value": 1
            },
            {
              "type": "float",
              "value": 100
            }
          ]
        }
      ]
    },
ガイストGも同様のパラメータがあった。