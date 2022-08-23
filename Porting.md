Info about porting fabric mods to forge. 

## Problems 

- mods adding mixins to places where forge already has a patch are a bit scary 
- forge registry shenanigans: it locks `Registry#register` to make you use deferred registers
- other multiplatform libraries used from common code need to have exactly the same method signatures for everything you use 
- still tedious. gradle script that generates mods.toml, mod main class that calls initializers, pack.mcmeta. Even automatically wrapping registry and FabricLoader calls with an ExpectPlatform abstraction should be possible
- if another mod does the same clever trick with having the fabric api packages, they'll conflict

## Tips 

- common code can check if it's running on forge by checking if the mod id `forge` is loaded
- architectury-loom lets you use yarn mappings on forge. if you stay with yarn when porting fabric mods you can merge upstream changes easily
- you must manually call your ModInitializer and ClientModInitializer from your forge mod
- forge must load `FabricOnForgeMod` as a mod, be careful when shadowing
- if you include the library in your jar, make sure to `relocate` all my packages so your mod doesn't conflict with this or others that try to do the same thing
- you must append `.fake` to the package name in the import of FabricLoader (see [fixes](https://github.com/LukeGrahamLandry/ForgedFabric/wiki/Fixes) about Architectury incompatibility) 