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
  - This is a List of Strings that Modules' Slots can allow for

### Armor Penetration Property 
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/ArmorPenProperty.java)
  - Key: `armor_pen`
  - This Property is a [complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)
  - This Property is ingame scaled with a limited growth function so high values don't get ridiculous.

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

### Potion Effect Property
  - [java](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/modules/properties/PotionEffectProperty.java)
  - Key: `applyPotionEffects`
  - This is a property that allows you to apply potion effects during certain events. (Eg. when you attack something with a modular item that has this module)
  - It is a JSON array of individual properties.
  - Each entry can have the following values:
    * (_mandatory_) `event`: (JSON text string) The name of the event to apply the potion effects during. See [NOT YET CREATED - the application events]. This property supports all ability events as well as the `hurt` event.
    * (_mandatory_) `target`: (JSON text string) The target to apply the effect to. This only matters in `hurt` events. Set to `target` to apply to the entity you're attacking, or set to `this` to apply to yourself when getting attacked. For ability events, always set this to `this`.
    * (_mandatory_) `duration`: ([Complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)) The duration of the effect to apply.
    * (_mandatory_) `amplifier`: ([Complex Number](https://github.com/Truly-Modular/Modular-Item-API/wiki/Complex-Number)) The amplifier/level of the effect to apply.
    * (_mandatory_) `effect`: (JSON text string) The potion effect to apply. This is the text identifier of the effect, so make sure you don't have typos.
    * (_optional_ <default: false>) `ambient`: (JSON boolean) Whether the effect to apply should be ambient. (Iirc this adds the blue outline to the effect display, like beacon effects)
    * (_optional_ <default: true>) `visible`: (JSON boolean) Whether this effect is visible. (Iirc this determines whether particles should be shown or not)
    * (_optional_ <default: true>) `showIcon`: (JSON boolean) Whether this effect should show it's icon.
    * (_optional_ <default: none>) `predicate`: (JSON text string) The id/location of a [loot predicate](https://minecraft.fandom.com/wiki/Predicate) that is required to apply this effect. You have access to the `this` entity(the entity the effect will be applied to), `origin`(position of the entity), the `killer`(attacking entity), and `direct_killer`(directly attacking entity, eg. the arrow that hit you).
    * (_optional_ <default: none>) `ability`: (JSON object/map) An individual property that defines a condition for applying the effect specifically for ability event application. You can define the following values:
      * (_optional_ <default: none>) `name`: (JSON text string) The name of the ability to apply this effect during. By default, all abilities are allowed, but by defining this field you can force one specific ability.
      * (_optional_ <default: none>) `useTime`: ([Integer Range](https://github.com/Truly-Modular/Modular-Item-API/wiki/Number-Range)) The range of use time ticks where this effect can be applied. Use this to force users to hold down for a specific amount time.
  - Example: TODO
