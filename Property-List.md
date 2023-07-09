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

### Armor Penetration Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/ArmorPenProperty.java)
  - Key: `armor_pen`
  - This Property is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)
  - This Property is ingame scaled with a limited growth function so high values dont get ridiculous.

### Atribute Property
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AttributeProperty.java)
  - Key: `attributes`
  - this is a fairly complex Property that aims to allow the setting of any Attribute.
  - It is a JSON array of individual Properties
  - each entry in the array has the following Properties
   - `attribute` : this is the Identifier of the Attribute in question. this is required
   - `value` : this is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number) and the value of the Attribute . this is required
   - `operation` : This is the Operation used. allowed values are `+`,`*`,`**`. this is required   
   - `slot` : The slot in witch the attribute should be active. this is required   
   - `uuid` : the UUID of the attribute. Same UUID without `seperateOnItem = true' will be merged into a single add on the Item this is optional
   - `seperateOnItem' : a Boolean value, defaults to false. if set to true this Entry will be listed seperatly on the Item
