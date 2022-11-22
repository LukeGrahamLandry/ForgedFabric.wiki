> this is mostly just an experiment. I might remove it cause it seems a big ugly to me 

Instead of forcing players to install lots of little libraries when you want to reuse code between projects, ForgedFabric provides a system for bundling multiple mods in one jar file.

## Alternatives

- jarjar: forge adds native support for loading bundled mods this way in 1.19+
- shadow: you can access a mod's code but Forge won't load it as a mod so event listener annotations, assets and mixins will not be processed 

## Disadvantages

- Your mod jar file will be larger
- Other developers whose work you depend on will earn less ad revenue 

## Usage 

Simply create the directory `src/main/resources/ff_bundle` in your development environment and place any mod jars you want installed there. These jars will be included in yours when you build your mod. When the game runs in production, these jars will be extracted and placed in the player's `minecraft/mods/ff_bundle` directory. (I think) Forge will automatically sort out which version to use if there are multiple available from different mods or manually installed by the user. 

> Make sure you check the license of mods you redistribute!

## Demo

![](https://user-images.githubusercontent.com/40009893/201027398-14b41f66-604b-4834-ae5e-5766ae462b58.mp4)

