Welcome to the Modular-Item-API wiki! This wiki aims to provide documentation and best practices for handling datapacks and resources using the Modular Item API.
This Wiki is split in a couple Parts Parts:

## Modules
- a seperete Json found in miapi/modules
- The API does not include any pre-built modules.
- Modules are not included within the API itself, but instead are outsourced to the addons to add.
- Modules need to be added to data/miapi/modules/anyPathOrNameFromHere.json
- Examples of modules can be found [here](https://github.com/Truly-Modular/Arsenal/tree/master/common/src/main/resources/data/miapi/modules).

## Synergies
- a seperate JSON found in miapi/synergies
- used to augment modules under certain conditions
- Examples of synergies can be found [here](https://github.com/Truly-Modular/Arsenal/tree/master/common/src/main/resources/data/miapi/synergies).

## Modular Converters
- a seperate JSON found in miapi/modular_converter
- used to convert other items into modular Items
- Examples of Modular Converters can be found [here](https://github.com/Truly-Modular/Arsenal/tree/master/common/src/main/resources/data/miapi/modular_converter).

## Create Options
- a seperate JSON found in miapi/create_options
- Gives create options on the Plus button in the GUI
- Examples of Create Options can be found [here](https://github.com/Truly-Modular/Arsenal/tree/master/common/src/main/resources/data/miapi/create_options).

## Materials
- a seperate JSON found in miapi/materials
- The API offers a diverse range of materials.
- Materials are loosely defined JSON files that serve as references for module statistics.
- Materials need to be added to data/miapi/materials/anyPathOrNameFromHere.json
- Full list of materials can be found [here](https://github.com/Truly-Modular/Modular-Item-API/tree/main/common/src/main/resources/data/miapi/materials).
- In addition Materials are generated at Runtime to increase Mod-Compatibility

## Properties
- Properties are responsible for providing modules with effects, statistics, and other attributes.
- The API includes an extensive selection of properties.
- Full list of included properties can be found [here](https://github.com/Truly-Modular/Modular-Item-API/wiki/Property-List).
- Addons can register their properties if so desired. It is adviced for addons to use ModID_property name to avoid collisions  
They need to register like seen in the [RegistryInventory](https://github.com/Truly-Modular/Modular-Item-API/blob/main/common/src/main/java/smartin/miapi/registries/RegistryInventory.java)
- Each property has its own way of handling JSON components, witch can be viewed in their Java class