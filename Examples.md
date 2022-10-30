- [Better Combat](https://github.com/LukeGrahamLandry/BetterCombat): Player attack animations based on Minecraft Dungeons
- [Combat Roll](https://github.com/LukeGrahamLandry/CombatRoll)
- [Power Scale](https://github.com/LukeGrahamLandry/PowerScale)

My 1.16 forks of these mods depend on ForgedFabric. The official 1.19 & 1.18 versions of Better Combat and Combat Roll take the strategy of copy pasting my fabric api reimplementation into their project rather than loading it from a separate library. So the code structure of their main package still works as an example but the gradle setup would be different if you're willing to use ForgedFabric as an external dependency. 