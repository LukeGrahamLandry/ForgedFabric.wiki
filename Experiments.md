## Using built fabric mod as a library for common code

Ideally I wouldn't even have to recompile th

Forge and fabric use different intermediary mappings for class/package names in their production jars. Forge uses official mappings and fabric uses intermediary like class_2134. So it just totally doesn't work when the code references vanilla classes at all. Also affects mixin refmaps but those could reasonably generated from the fabric ones. 

Perhaps this limitation is a positive for licensing concerns. Since creating a forge port will require access to the original mod's source code and the ability to setup a environment which is a nice little impediment for people stealing things. Otherwise i'd have to implement a license checker that reads the fabric.mod.json. 

## Intercept calls to vanilla registries with a mixin

Forge locks the registries at certain times so what if when the fabric code made a call to Registry#register, a mixin intercepted that and redirected it to a forge DeferredRegister. 

- when am i confident that all the DeferredRegisters that will be created are ready is also after all the mod's initializers have had a chance to register their things
- what is the method signature of a method with a generic parameter with no bound? I feel like the type should just be Object. when i was testing this my mixins weren't running properly for other reasons so i should take another look

> i've got a solution that requires just using my version of the register method but I'd like to figure out how to do it without making people change their code