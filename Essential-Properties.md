These Properties are essential to how the Module and how the Item in general is build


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