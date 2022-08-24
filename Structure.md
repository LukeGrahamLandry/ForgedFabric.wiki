Any parts of the fabric api that are used must be duplicated in this library.
The api classes must have exactly the same names, methods and package structure.
Then their functionality is reimplemented using forge events or mixins.

The signature of methods and fields must match the fabric api exactly to avoid NoSuchFieldError/NoSuchMethodError.
For example, it is not enough for `ServerPlayConnectionEvents#register` to accept a `TriConsumer<ServerPlayNetworkHandler, PacketSender, MinecraftServer>`,
it must take a `Join` which is a functional interface that exposes a `onPlayReady` method corresponding to that consumer.
Also, interfaces must be in the same package/class as they are in the fabric api. In that example, the `PackeSender` must be an inner class since it will not be found if it is its own file in the package.
Make sure the return types of methods are the same! Even though the result is never used by the mod, `ServerPlayNetworking#registerGlobalReceiver` must return a boolean or the method will not be recognized. 

ForgedFabric may be added to your project as a dependency. Take care that event handlers get registered properly when shadowed. 

I should eventually split the project into modules the same way the fabric api is setup but I'm not in the mood to fight with gradle about it currently. Would be the first step into being a real fork so I can merge things easily as the fabric api gets updates. 