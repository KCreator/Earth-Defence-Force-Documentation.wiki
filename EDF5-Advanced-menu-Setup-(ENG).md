# The Hud/Menu system for EDF 5 is connected to many files this is meant to be a guide on helping changing the major part of the menu system

### Shortcuts
[Mission config](https://github.com/KCreator/Earth-Defence-Force-Documentation/wiki/EDF5-Advanced-menu-Setup-(ENG)#defaultpackageconfig)  
[Loading Screen tips](https://github.com/KCreator/Earth-Defence-Force-Documentation/wiki/EDF5-Advanced-menu-Setup-(ENG)#LOADING-SCREEN)  

## DEFAULTPACKAGE\CONFIG 
```
OFF = Offline,                  ON = Online,
DLCOFF1 = DLC 1 Offline,        DLCON1 = DLC 1 Online,
DLCOFF2 = DLC 2 Offline,        DLCON2 = DLC 2 Online,
1 = easy, 2 = normal, 3 = Hard, 4 = Hardest, 5 = Inferno

=====================================================

TEXTTABLE_XBOX.%LOCALE%.TXT.SGO will have GameMode_Scenario & GameMode_DescScenario to change or add text
() anything in this bellow can be changed to anything

{
  "type": "ptr",
  "value": [
    {"type": "string", "value": "(GameMode_Scenario)"},
    {"type": "string", "value": "(GameMode_DescScenario)"},
    {"type": "string", "value": "(UseScenarioImage).dds"},
    {"type": "string", "value": "(Song to use in the music files)"},
    {"type": "string", "value": "MAIN.GST"},
    {
      "type": "ptr",
      "value": [
        {"type": "string", "value": "app:/Mission/(MissionList).sgo"},
        {"type": "string", "value": "app:/Mission/(MissionText).sgo"},
        {"type": "string", "value": "app:/Mission/(MissionImage).rab"}
      ]
    },
    {
      "type": "ptr",
      "value": [
        {
          "type": "ptr",
          "value": [
            {
              "type": "ptr",
              "value": [
                {{{missionDifficultyScale}}}
              ]
            },
            {
              "type": "ptr",
              "value": [
                {{{PlayerCountDiffScale}}}
              ]
            },
            {
              "type": "ptr",
              "value": [
                {{{WeaponDrops}}}
              ]
            },
            {
              "type": "ptr",
              "value": [
                {{{OnlineCorrection}}}
              ]
            },
            {
              "type": "ptr",
              "value": [
                {{{InfantryCorrection}}}
              ]
            },
            {
              "type": "ptr",
              "value": [
                {{{VehicleCorrection}}}
              ]
            },
            {
                "type": "ptr",
                "value": [
                  {{{Weapon Limit}}}
                ]
            },
            {
            "type": "ptr",
            "value": [
              {{{Online Armor Limit}}}
            ]
           }
          ]
        },
        {
          Repeated 4 more times to set Normal, Hard, Hardest, Inferno Difficultys
        }
      ]
    },
    {{{OVERALL}}}
    {
      "type": "ptr",
      "value": [
        {{{LocalPlayerCount}}}
      ]
    }
  ]
},

====================================================={{{missionDifficultyScale}}}


{"type": "float", "value": Difficulty at the start of the game mission pack mode},
{"type": "float", "value": Difficulty at the end of the game mission pack mode}
Divided by 10 to get the actual multiplier


{"type": "float", "value": 5},                        OFF|ON
{"type": "float", "value": 15}                        1  |1

{"type": "float", "value": 10},                       DLCOFF1|DLCON1
{"type": "float", "value": 15}                        1      |1

{"type": "float", "value": 15},                       DLCOFF2|DLCON2
{"type": "float", "value": 20}                        1      |1

{"type": "float", "value": 10},                       OFF
{"type": "float", "value": 24}                        2

{"type": "float", "value": 17},                       DLCOFF1
{"type": "float", "value": 24}                        2

{"type": "float", "value": 10},                       ON
{"type": "float", "value": 25}                        2

{"type": "float", "value": 17},                       DLCON1
{"type": "float", "value": 25}                        2

{"type": "float", "value": 20},                       OFF|ON
{"type": "float", "value": 60}                        3  |3

{"type": "float", "value": 24},                       DLCOFF2|DLCON2
{"type": "float", "value": 40}                        2      |2

{"type": "float", "value": 40},                       DLCOFF1|DLCON1
{"type": "float", "value": 60}                        3      |3

{"type": "float", "value": 60},                       DLCOFF2|DLCON2
{"type": "float", "value": 110}                       3      |3

{"type": "float", "value": 70},                       OFF|ON
{"type": "float", "value": 150}                       4  |4

{"type": "float", "value": 110},                      DLCOFF1|DLCON1
{"type": "float", "value": 150}                       4      |4

{"type": "float", "value": 150},                      DLCOFF2|DLCON2
{"type": "float", "value": 220}                       4      |4

{"type": "float", "value": 160},                      OFF|ON
{"type": "float", "value": 280}                       5  |5

{"type": "float", "value": 220},                      DLCOFF1|DLCON1
{"type": "float", "value": 280}                       5      |5

{"type": "float", "value": 250},                      DLCOFF2|DLCON2
{"type": "float", "value": 330}                       5      |5

====================================================={{{PlayerCountDiffScale}}}


{"type": "float", "value": 1 Player Diff Scale},
{"type": "float", "value": 2 Players Diff Scale},
{"type": "float", "value": 3 Players Diff Scale},
{"type": "float", "value": 4 Players Diff Scale}


{"type": "float", "value": 1},                        OFF      |DLCOFF1  |DLCOFF2  
{"type": "float", "value": 1},                        1,2,3,4,5|1,2,3,4,5|1,2,3,4,5
{"type": "float", "value": 1},
{"type": "float", "value": 1}

{"type": "float", "value": 1.2000000476837158},       ON |DLCON1|DLCON2
{"type": "float", "value": 0.800000011920929},        1,2|1,2   |1,2
{"type": "float", "value": 1},
{"type": "float", "value": 1.2000000476837158}

{"type": "float", "value": 1.2000000476837158},       ON|DLCON1|DLCON2
{"type": "float", "value": 0.8999999761581421},       3 |3     |3
{"type": "float", "value": 1.0499999523162842},
{"type": "float", "value": 1.2000000476837158}

{"type": "float", "value": 1.2000000476837158},       ON|DLCON1|DLCON2
{"type": "float", "value": 1},                        4 |4     |4
{"type": "float", "value": 1.100000023841858},
{"type": "float", "value": 1.2000000476837158}

{"type": "float", "value": 1.2000000476837158},       ON|DLCON1|DLCON2
{"type": "float", "value": 1.100000023841858},        5 |5     |5
{"type": "float", "value": 1.149999976158142},
{"type": "float", "value": 1.2000000476837158}

====================================================={{{WeaponDrops}}}


{"type": "float", "value": Minimum value of the upper limit of the LV to be produced},
{"type": "float", "value": Maximum value of the upper limit of the LV to be produced},
{"type": "float", "value": Range of falling levels
                           0.20000000298023224}       0-5
                           0.25}                      0-10
                           0.30000001192092896}       5-15
                           1}                         10-35
}
The level cap will be times by 25.


{"type": "float", "value": 0},                        OFF|ON
{"type": "float", "value": 0.949999988079071},        1  |1
{"type": "float", "value": 0.20000000298023224}

{"type": "float", "value": 0},                        OFF|ON
{"type": "float", "value": 1},                        2  |2
{"type": "float", "value": 0.20000000298023224}

{"type": "float", "value": 0.10000000149011612},      OFF|ON
{"type": "float", "value": 2},                        3  |3
{"type": "float", "value": 0.25}

{"type": "float", "value": 0.5},                      DLCOFF1|DLCON1|DLCOFF2
{"type": "float", "value": 1},                        1,2    |1,2   |2
{"type": "float", "value": 0.20000000298023224}

{"type": "float", "value": 1},                        DLCOFF2|DLCON2
{"type": "float", "value": 1.5},                      1,2    |1
{"type": "float", "value": 0.20000000298023224}

{"type": "float", "value": 1},                        DLCOFF1|DLCON1
{"type": "float", "value": 1.5499999523162842},       3      |3
{"type": "float", "value": 0.25}

{"type": "float", "value": 1.7599999904632568},       OFF|ON
{"type": "float", "value": 3},                        4  |4
{"type": "float", "value": 0.30000001192092896}

{"type": "float", "value": 1.774999976158142},        DLCOFF2|DLCON2
{"type": "float", "value": 2.5},                      2,3    |3
{"type": "float", "value": 0.25}

{"type": "float", "value": 2},                        OFF|ON
{"type": "float", "value": 4},                        5  |5
{"type": "float", "value": 1}

{"type": "float", "value": 2.380000114440918},        DLCOFF1|DLCON1
{"type": "float", "value": 3},                        4      |4
{"type": "float", "value": 0.30000001192092896}

{"type": "float", "value": 3},                        DLCOFF2|DLCON2
{"type": "float", "value": 3.5},                      4      |4
{"type": "float", "value": 0.30000001192092896}

{"type": "float", "value": 4},                        DLCOFF1|DLCON1
{"type": "float", "value": 4.5},                      5      |5
{"type": "float", "value": 1}

{"type": "float", "value": 4.25},                     DLCOFF2|DLCON2
{"type": "float", "value": 4.75},                     5      |5
{"type": "float", "value": 1}

====================================================={{{OnlineCorrection}}}


{"type": "float", "value": Durability},
{"type": "float", "value": Firepower},
{"type": "float", "value": Allways 1?} 


{"type": "float", "value": 1},                        OFF      |DLCOFF1  |DLCOFF2  
{"type": "float", "value": 1},                        1,2,3,4,5|1,2,3,4,5|1,2,3,4,5
{"type": "float", "value": 1}

{"type": "float", "value": 1.7999999523162842},       ON|DLCON1|DLCON2
{"type": "float", "value": 1.5},                      1 |1     |1
{"type": "float", "value": 1}

{"type": "float", "value": 2.4000000953674316},       ON|DLCON1|DLCON2
{"type": "float", "value": 2},                        2 |2,3   |2
{"type": "float", "value": 1}

{"type": "float", "value": 2.299999952316284},        ON|DLCON1|DLCON2
{"type": "float", "value": 2},                        3 |4     |3
{"type": "float", "value": 1}

{"type": "float", "value": 2.200000047683716},        ON |DLCON1
{"type": "float", "value": 2},                        4,5|5
{"type": "float", "value": 1}

{"type": "float", "value": 2.0999999046325684},       DLCON2
{"type": "float", "value": 2},                        4
{"type": "float", "value": 1}

{"type": "float", "value": 2},                        DLCON2
{"type": "float", "value": 2},                        5
{"type": "float", "value": 1}

====================================================={{{InfantryCorrection}}}


{"type": "float", "value": Durability},
{"type": "float", "value": Firepower} 


{"type": "float", "value": 1},                        OFF|ON|DLCOFF1|DLCON1|DLCOFF2|DLCON2
{"type": "float", "value": 0.75}                      1  |1 |1      |1     |1      |1

{"type": "float", "value": 0.5},                      OFF|DLCOFF1|DLCOFF2
{"type": "float", "value": 0.5}                       2  |2      |2

{"type": "float", "value": 0.75},                     OFF|DLCOFF1|DLCOFF2
{"type": "float", "value": 0.5}                       3  |3      |3

{"type": "float", "value": 1},                        OFF|ON|DLCON1|DLCON1|DLCOFF2|DLCON2
{"type": "float", "value": 0.5}                       4  |2 |4     |2     |4      |2

{"type": "float", "value": 1.25},                     OFF|ON|DLCOFF1|DLCON1|DLCOFF2|DLCON2
{"type": "float", "value": 0.5}                       5  |3 |5      |3     |5      |3

{"type": "float", "value": 1.5},                      ON |DLCOFF1|DLCON2
{"type": "float", "value": 0.5}                       4,5|4,5    |4,5

====================================================={{{VehicleCorrection}}}


{"type": "float", "value": Durability},
{"type": "float", "value": Firepower} 


{"type": "float", "value": 1},                        OFF      |DLCOFF1  |DLCOFF2  
{"type": "float", "value": 1}                         1,2,3,4,5|1,2,3,4,5|1,2,3,4,5

{"type": "float", "value": 1.7999999523162842},       ON|DLCON1|DLCON2
{"type": "float", "value": 1.7999999523162842}        1 |1     |1

{"type": "float", "value": 2},                        ON |DLCON1|DLCON2
{"type": "float", "value": 1.5}                       2,3|2,3   |2,3

{"type": "float", "value": 1.75},                     ON|DLCON1|DLCON2
{"type": "float", "value": 1.5}                       4 |4     |4

{"type": "float", "value": 1.5},                      ON|DLCON1|DLCON2
{"type": "float", "value": 1.5}                       5 |5     |5

====================================================={{{Weapon limit}}}


{"type": "float", "value": weapon level limit at the start of the mission pack list},
{"type": "float", "value": weapon level limit at the end of the mission pack list}
The level cap will be times by 25. TO DISABLE -1


{"type": "float", "value": -1},                       DLCON1|DLCON2
{"type": "float", "value": -1}                        5     |5

{"type": "int", "value": 0},                          OFF      |DLCOFF1  |DLCOFF2  
{"type": "int", "value": 0}                           1,2,3,4,5|1,2,3,4,5|1,2,3,4,5

{"type": "float", "value": 0.10000000149011612},      ON
{"type": "float", "value": 1.100000023841858}         1,2

{"type": "float", "value": 0.20000000298023224},      ON
{"type": "float", "value": 2.0999999046325684}        3

{"type": "float", "value": 0.6000000238418579},       DLCON1
{"type": "float", "value": 1.100000023841858}         1,2

{"type": "float", "value": 1.100000023841858},        DLCON2
{"type": "float", "value": 1.600000023841858}         1,2

{"type": "float", "value": 1.100000023841858},        DLCON1
{"type": "float", "value": 1.649999976158142}         3

{"type": "float", "value": 1.875},                    DLCON2
{"type": "float", "value": 2.5999999046325684}        3

{"type": "float", "value": 2.0999999046325684},       ON|DLCON1
{"type": "float", "value": 3.0999999046325684}        4 |4

{"type": "float", "value": 3.0999999046325684},       DLCON2
{"type": "float", "value": 3.5999999046325684}        4

{"type": "float", "value": 2.4000000953674316},       ON
{"type": "float", "value": 3.200000047683716},        5
{"type": "float", "value": 3.999000072479248},
{"type": "float", "value": 3.999000072479248}

====================================================={{{Online Armor Limit}}}


{"type": "int", "value": Armor limit at the start of the game mission pack mode},
{"type": "int", "value": Armor limit at the end of the game mission pack mode}
The values are set with a negitive percentage to each class
Fencer     = -19.975%
AirRaider  = -35.98%
Ranger     = -35.98%
Wing Diver = -59.985%


{"type": "int", "value": 350},                        ON
{"type": "int", "value": 2000}                        1,2

{"type": "int", "value": 700},                        ON
{"type": "int", "value": 4500}                        3

{"type": "int", "value": 1100},                       DLCON1
{"type": "int", "value": 2000}                        1,2

{"type": "int", "value": 2000},                       DLCON2
{"type": "int", "value": 3500}                        1,2

{"type": "int", "value": 2600},                       DLCON1
{"type": "int", "value": 4500}                        3

{"type": "int", "value": 4500},                       DLCON2
{"type": "int", "value": 7000}                        3

{"type": "int", "value": 4500},                       ON
{"type": "int", "value": 8000}                        4

{"type": "int", "value": 6200},                       DLCON1
{"type": "int", "value": 8000}                        4

{"type": "int", "value": 8000},                       DLCON2
{"type": "int", "value": 14000}                       4

{"type": "int", "value": 8000},                       ON
{"type": "int", "value": 20000}                       5

{"type": "int", "value": 14000},                       DLCON1
{"type": "int", "value": 20000}                        5

{"type": "int", "value": 20000},                       DLCON2
{"type": "int", "value": 25000}                        5

====================================================={{{OVERALL}}}

{"type": "int", "value": Is online?},
{"type": "int", "value": Menu Mission pack?},
{"type": "int", "value": Is online?},
{"type": "int", "value": Unknown but allways 0?},


{"type": "int", "value": 0},                          OFF
{"type": "int", "value": 0},
{"type": "int", "value": 0},
{"type": "int", "value": 0},

{"type": "int", "value": 1},                          ON
{"type": "int", "value": 0},
{"type": "int", "value": 1},
{"type": "int", "value": 0},

{"type": "int", "value": 0},                          DLCOFF1
{"type": "int", "value": 1},
{"type": "int", "value": 0},
{"type": "int", "value": 0},

{"type": "int", "value": 1},                          DLCON1
{"type": "int", "value": 1},
{"type": "int", "value": 1},
{"type": "int", "value": 0},

{"type": "int", "value": 0},                          DLCOFF2
{"type": "int", "value": 2},
{"type": "int", "value": 0},
{"type": "int", "value": 0},

{"type": "int", "value": 1},                          DLCON2
{"type": "int", "value": 2},
{"type": "int", "value": 1},
{"type": "int", "value": 0},

====================================================={{{LocalPlayerCount}}}

{"type": "int", "value": 1},                          OFF|DLCOFF1|DLCOFF2
{"type": "int", "value": 2}

{"type": "int", "value": 1}                           ON|DLCON1|DLCON2
```

## LOADING-SCREEN
The images for the loading screen tips information is stored in 2 different locations, The text description per image is found in the ```TEXTTABLE_XBOX.(language).TXT.SGO``` and find the ```Loading_Desc_0**``` & ```Loading_Title_0**``` strings to add/remove/edit the text as needed. 
while the ```LOADINGIMAGESETTING.SGO``` controls how many loading images appear on the tips_max_number integer (Default is 24), also images can have alt forms if layed out as  ```LOADINGIMAGEXX.(language).DDS```


