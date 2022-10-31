What parts of the Fabric API have been implemented by ForgedFabric in each version.  

## pending release

- only fire hud render event for ElementType.ALL which fixes a texture state leak in my combat roll fork 

## 0.0.6

- correctly report to forge when a packet is unhandled instead of crashing if you don't declare a handler
- remove log spam when sending packets
- figure out automatic publishing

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

