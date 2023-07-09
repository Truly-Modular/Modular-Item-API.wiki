### Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AbilityProperty.java)
  - Key: `abilities`
  - The Ability property is a JSON array.
  - It is interpreted as a priority list of potential abilities.
  - Abilities determine the right-click behavior of items.

### Allowed Material Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AllowedMaterial.java)
  - Key: `allowedMaterial`
  - This property is a JSON Object.
  - Example :
`    "allowedMaterial": {
        "allowedMaterials": [
            "wood",
            "stone",
            "metal",
            "crystal"
        ],
        "cost": 1
    },`
  - the JSON key allowedMaterials is a List of allowed material keys/material group names.
  - the Cost key is a number and describes how much of that material is needed.

### Allowed Slots Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AllowedSlots.java)
  - Key: `allowedInSlots`
  - This Property is a JSON array
  - This is a List of Strings that ModulesSlots can allow for
