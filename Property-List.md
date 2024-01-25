Default Property Types:
# Property Types;
## Double Property
  - Double Properties consist of a complex number. They have the full capabilities like a Attribute has
  - allowed jsons include 
    - `"propertyKey":5`
    - `"propertyKey":"5"`
    - `"propertyKey":"5*20*[material.density]"`
    - `"propertyKey":{
                "operation": "**",
                "value": "0.5"
            }`
    - `"propertyKey":true` -> this is equivalent to 1
  - They are resolved like attributes, so first everything gets added, then all multipliers with "*" as Operation are added together, then all Multipliers with "**" are used to multiply the result.
## Boolean Property
  - behaves like a double Property, it is considered true if the total value is above 0

# Full Property List

## Esential Properties for Modules

### Name Property
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/NameProperty.java)
  - Key: `name`
  - This property is a String.
  - This property is REQUIRED on each module
  - Example :
`"name": "blade_dagger",`

### Slot Property
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/SlotProperty.java)
  - Key: `slots`
  - Example :
`"slots": {
        "0": {
            "allowed": ["sword_blade","sword_blade_small","sword_blade_large"],
            "transform": {"rotation": {"x": 0.0, "y": 0.0, "z": 0.0}, "translation": {"x": 3.0, "y": 3.0, "z": 0.0},"scale": {"x": 1.0, "y": 1.0, "z": 1.0}}
        }
    },`
  - this Property manages allowed submodules. its a Map by slotId(a Integer)
  - Each moduleSlot has a List of allowed modules and a transform from the local position

### Allowed Slots Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AllowedSlots.java)
  - Key: `allowedInSlots`
  - Example :
`    "allowedInSlots": ["sword_guard","polearm_blade"],`
  - This Property is a JSON array
  - This is a List of Strings that Modules' Slots can allow for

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

## Ability Properties
Abilities control Right Click behaviour of an Item

### Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AbilityProperty.java)
  - Key: `abilities`
  - This Property is a List of String keys, it order determines the Order of Right Click Abilites
  - Abilities set higher are tried first, f.e. `abilities:[        "axe_ability", "throw"]` this would use an axes Strip ability, but if not targeting anything it will try to throw the item instead

### Block Ability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/BlockProperty.java)
  - Key: `blocking`
  - This Property is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)
  - Its main use is for scaling the Block Ability



## Projectile Related Property


### Airdrag Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AirDragProperty.java)
  - Key: `air_drag`
  - This Property is a [Double Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List#double-property)
  - This Property scales how fast a Projectile looses Speed in air, needs to be between 0 and 1, values above 1 dont lose any speed.

### Arrow Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/ArrowProperty.java)
  - Key: `is_arrow`
  - This Property is a [Boolean Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#boolean-property)
  - This Property determines if a Projectile is internally treated like an arrow or thrown Item, this changes some damage calculations

### Enderpearl Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/EnderpearlProperty.java)
  - Key: `is_enderpearlg`
  - This Property is a [Boolean Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#boolean-property)
  - If true lets Projectiles behaves like an Enderpearl on impact, teleporting the player

## Enchantment Related Properties

### Allowed Enchants Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/EnchantmentProperty.java)
  - Key: `enchantments`
  - This Property is a List of allowed or Forbidden Enchants
  - Example `"crafting_enchants":"allowed:"["minecraft:sharpness","minecraft:protection"]`
  - Alows for "allowed" and "forbidden" respecivly
  - This Property determins if an Enchantment can be put onto an Item

### Crafting Enchants Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/CraftingEnchantProperty.java)
  - Key: `crafting_enchants`
  - This Property is a Map of Enchantment Identifiers
  - Example `"crafting_enchants":{"minecraft:sharpness":5,"minecraft:protection":3}
  - This Property will enchant the Item on Craft with those Enchantments, if the Item allows for this Enchantment

### Fake Enchants Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/FakeEnchantProperty.java)
  - Key: `fake_enchant`
  - This Property is a Map of Enchantment Identifiers
  - Example `"fake_enchant":{"minecraft:sharpness":5,"minecraft:protection":3}
  - This Property will enchant try to fake the Enchantment onto the item, no Glint or Tooltip will be seen, but in the Crafter GUI u should be able to see the Enchantment

## Other Properties

### Armor Penetration Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/ArmorPenProperty.java)
  - Key: `armor_pen`
  - This Property is a [Double Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/_edit#double-property)
  - This Property is ingame scaled with a limited growth function so high values don't get ridiculous.

### Snow Walk Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/CanWalkOnSnow.java)
  - Key: `canWalkOnSnow`
  - This Property is a [Boolean Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#boolean-property)
  - if set to true and on Boots the player can walk over powdered snow like if hes wearing leather boots


### Channeling Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/ChannelingProperty.java)
  - Key: `channeling`
  - This Property is a [Boolean Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#boolean-property)
  - If true lets Projectiles summon lightning on Impact like if it was enchanted with Channeling

### Cryo Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/CryoProperty.java)
  - Key: `cryo`
  - This Property is a [Double Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#double-property)
  - This Property applies Cryo on ArrowHit if it is on the arrow. The higher the value, the longer and higher the applied Cryo effect is.  
For details check the Java implementation

### Display Name Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/DisplayNameProperty.java)
  - Key: `displayName`
  - This Property is a simple String containing the Language key for the Items Displayname

### Durability Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/DurabilityProperty.java)
  - Key: `cryo`
  - This Property is a [Double Property](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List/#double-property)
  - This Property determines the total Durability of the Item

### Enchantments Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/EnchantmentProperty.java)
  - Key: `enchantments`
  - This Property contains an allowList and denyList of Enchantments, check the Java Implementations or example Modules for details

### EquipmentSlot Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/EquipmentSlotProperty.java)
  - Key: `equipmentSlot`
  - This Property allows for a String for the prefered equipment slot, this is a bit wonky due to minecrafts behaviour sometimes, it is recommnended to stick to the slots the Itemclass behind the Id is registered for.

### Attribute Property
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/AttributeProperty.java)
  - Key: `attributes`
  - this is a fairly complex Property that aims to allow the setting of any Attribute.
  - It is a JSON array of individual Properties
  - each entry in the array has the following Properties
    * `attribute` : this is the Identifier of the Attribute in question. this is required
    * `value` : this is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number) and the value of the Attribute . this is required
    * `operation` : This is the Operation used. allowed values are `+`,`*`,`**`. this is required   
    * `slot` : The slot in witch the attribute should be active. this is required   
    * `uuid` : the UUID of the attribute. Same UUID without `seperateOnItem = true' will be merged into a single add on the Item this is optional
    * `seperateOnItem` : a Boolean value, defaults to false. if set to true this Entry will be listed seperatly on the Item

### Crafting Condition Property Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/CraftingConditionProperty.java)
  - Key: `crafting_condition`
  - this property contains 3 Conditions:
      * (_optional_ <default: none>) `visible`: ([Condition](https://github.com/Truly-Modular/Modular-Item-API/wiki/Conditions)) if this module should be showen in the Crafting UI
      * (_optional_ <default: none>) `craftable`: ([Condition](https://github.com/Truly-Modular/Modular-Item-API/wiki/Conditions)) if this module should be clickAble in the Crafting UI
      * (_optional_ <default: none>) `on_craft`: ([Condition](https://github.com/Truly-Modular/Modular-Item-API/wiki/Conditions)) if this module should be Craftable in the Crafting UI