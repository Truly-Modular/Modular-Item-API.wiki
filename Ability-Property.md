These Properties either scale or directly influence right click abilities

### Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AbilityProperty.java)
  - Key: `abilities`
  - The Ability property is a JSON array.
  - It is interpreted as a priority list of potential abilities.
  - Abilities determine the right-click behavior of items.

### Block Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/BlockProperty.java)
  - Key: `blocking`
  - This Property is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)
  - Its main use is for scaling the Block Ability

### Circle Attack Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/BlockProperty.java)
  - Key: `circleAttack`
  - Example :
`    "circleAttack": {
        "damage": 1.5,
        "range": 5,
        "minHold": 10,
        "cooldown": 50,
        "particles": [
            {
                "particle": "minecraft:sweep_attack",
                "count": 0,
                "rangePercent": 0.75
            },
            {
                "particle": "minecraft:bubble",
                "count": 0,
                "rangePercent": 0.3
            }
        ]
    },`
  - Its main use is for controlling the Circle Attack Property