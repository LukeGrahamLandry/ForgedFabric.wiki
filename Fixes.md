Problems solved during the development of ForgedFabric. Recorded in the hopes of learning from my past mistakes.

### NoSuchFieldError/NoSuchMethodError on fabric api classes

> They must be reimplemented in ForgedFabric with exactly the same signature. That's what the VM cares about

### ModelPredicateProviderRegistry patch

Forge renames one version of the register method to registerGeneric.

> I just implement `FabricModelPredicateProviderRegistry` and make mods use that instead of the vanilla version

### Architectury incompatibility

Anything that uses Architectury ExpectPlatform is incompatible because it detects the loader by seeing if it can find `net.fabricmc.loader.api.FabricLoader` so it tries to load whatever.fabric.WhateverImpl but that check happens in a generated class so it doesnt depend on their api but I can't mixin to every mod's version of `architectury_inject_FTBQuests1165_common_49eeee4dc6e446f598ef468ed50261c9.PlatformMethods#getModLoader` and anyway that hash is different every version. Only thing I can think of is just don't expose that class and use something else to detect loaded mods

I'm proud of this because I set out to mimic fabric so its mods could run on forge with as few changes as possible and accidentally tricked one of the most popular systems for developing multi-platform mods into thinking it really was running on fabric.

> I added `.fake` to the package name of `FabricLoader` but this means mods must change their code where they implement this so I'd like to have a better solution 

### Forge clearing byte buffers

After forge sends a byte buffer over the network it seems to clear it. This is a problem for mods that try to cache their encoded packets (like Better Combat). 

> I just call .copy() on the byte buffers in the networking `send` implementations before passing it to forge

### Forge locking registries

Forge only allows things to be registered at certain times and doesn't let you call `Registry#register` directly.

> Currently I provide `FFPlatformHelper#register` which can replace any calls to `Registry#register` to redirect them to a deferred register that forge can deal with. Multiplatform mods can use ExpectPlatform to choose between them