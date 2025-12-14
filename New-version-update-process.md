This page describes the steps I follow when updating to a new minecraft version in case anyone other than me tries to do it for future (or previous) versions.

## CMake udpate

This is quite simple, in the main CMakeLists.txt file, the ``GameVersionValues`` and ``ProtocolVersionValues`` both need to be extended with the new version and the matching protocol (/!\ even if the protocol version hasn't changed, both lists need to have the same number of elements).

## Assets update

``./Assets/version/custom`` folder needs to be filled with the updated files.
- ``Biomes.json`` is a list of existing biomes for this version. In addition to id and name, there are three other fields (rainfall, temperature and biomeType) used only for the internal renderer (grass/leaves/water tint)
- ``Items.json`` has the same format than the one exported by the [data generator](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Data_Generators), with some additional fields added for max stack size (when not 64) and durability (for tools/armor)
- ``Blocks.json`` is the mapping extracted by the [data generator](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/Data_Generators)
- ``Blocks_info.json`` is a custom file with additional infos for each type of block (hardness, mining tools, colliders etc...). Best way to update is to copy the one of the previous version and add/remove entries based on the ``Blocks.json`` file for both versions. It is very uncommon that older entries need to be updated.
- ``blockstates`` and ``models`` folders contain model files for blocks that are not present in the minecraft assets files (mostly entity blocks like chests or banners). It is pretty uncommon to have to add something in here, but if it's the case, you can check the format on the corresponding [wiki](https://minecraft.wiki/w/Model) [pages](https://minecraft.wiki/w/Blockstates_definition).

Note that if a file hasn't changed since a previous version, you can simply add it to the ``previous_custom_files.txt`` file so the repo only contains one instance of each unique file instead of one copy per minecraft version.


WIP WIP