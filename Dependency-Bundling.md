Instead of forcing players to install lots of little libraries when you want to reuse code between projects, ForgedFabric provides a system for bundling multiple mods in one jar file. (implemented in 0.0.8+)

## Alternatives

- jarjar: forge adds native support for loading bundled mods this way in 1.19+
- shadow: you can access a mod's code but Forge won't load it as a mod so event listener annotations, assets and mixins will not be processed 

## Usage 

Simply create the directory `src/main/resources/ff_bundle` in your development environment and place any mod jars you want installed there. These jars will be included in yours when you build your mod. When the game runs in production, these jars will be extracted and placed in the player's `minecraft/mods/ff_bundle` directory. (I think) Forge will automatically sort out which version to use if there are multiple available from different mods or manually installed by the user. 

> Make sure you check the license of mods you redistribute!

## Disadvantages

- Your mod jar file will be larger
- Other developers whose work you depend on will earn less ad revenue 