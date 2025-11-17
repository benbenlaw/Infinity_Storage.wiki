Welcome to the Infinity_Storage wiki!

To create a custom drive do this inside kubejs startup 

```js
StartupEvents.registry("item", (event) => {

   event.create("test:stone_drive", 'infinity_drive')
       .infinityStack("minecraft:stone")

   event.create("test:sand", 'infinity_drive')
       .infinityStack("minecraft:sand")

   event.create("test:lava", 'infinity_drive')
       .infinityFluidStack("minecraft:lava")
})```