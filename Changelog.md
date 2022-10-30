What parts of the Fabric API have been implemented by ForgedFabric in each version.  

## 0.0.5

ZsoltMolnarrr/TinyConfig

- update to 2.1.0

## 0.0.4

FFPlatformHelper

- register

Events

- `CommandRegistrationCallback`

## 0.0.3

- Move `FabricLoader` to `.fake` package to fix incompatibility with Architectury 
- Allow mods to cache packet data by only sending a copy to forge

## 0.0.2

- stop requiring mods to manually register their packets
- remove `EventRegistry` and rely on forge's annotations to register events

## 0.0.1

Loader

- `ClientModInitializer`
- `ModInitializer`
- `FabricLoader`

Events

- `ServerLifecycleEvents$ServerStarted`
- `ClientLifecycleEvents$ClientStarted`
- `ItemTooltipCallback`
- `HudRenderCallback`
- `ServerPlayConnectionEvents$Join`
- `ServerPlayConnectionEvents$Join`
- `KeyBindingHelper`

Networking

- `ClientPlayNetworking#registerGlobalReceiver` & `ClientPlayNetworking#send`
- `ServerPlayNetworking#regsisterGlobalReceiver` & `ClientPlayNetworking#send`
- `PacketByteBufs#create`
- `PlayerLookup#tracking` & `PlayerLookup#around`

ZsoltMolnarrr/TinyConfig

- `ConfigManager` 

