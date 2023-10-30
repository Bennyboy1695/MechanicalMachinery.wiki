With KubeJS along side the mod you get access to a bunch of different options you can do to the mod.
this involves adding or removing recipes and adding custom meshes.

### Recipes
Recipes are done in the server_scripts section and can be reloaded on the go to do changes
```
ServerEvents.recipes(event => { 
//Basic Sifting 
event.recipes.mechanicalmachinery.sifter(["mechanicalmachinery:mesh", "#forge:sand"], ["minecraft:clay"]) 

//To add a required fluid use:
//Specifying an amount of fluid makes it consume that amount of fluid on recipe completion
event.recipes.mechanicalmachinery.sifter(["mechanicalmachinery:mesh", "#forge:sand", Fluid.of("minecraft:water", 50)], ["minecraft:clay"]) 

//Anything after the results (in this case clay) is optional and will have defaults if not specified 
//This changes the processing time. Although the default is 100 
event.recipes.mechanicalmachinery.sifter(["mechanicalmachinery:mesh", "#forge:sand"], ["minecraft:clay"], 100)
 
//This adds 0.4 to the stress while this recipe is happening 
event.recipes.mechanicalmachinery.sifter(["mechanicalmachinery:mesh", "#forge:sand"], ["minecraft:clay"], 100, 0.4) 
})
```


### Custom Meshes
To add a custom mesh you must put it in the startup_scripts section. This section is not reloadable and requires a game restart to apply changes
```
StartupEvents.registry('item', event => { event.create("example_mesh", "mechanicalmachinery:mesh").color(0, 0x2a2c8b).displayName("Example Mesh") })
```

Any mesh's created with this method will automatically have a parent model of the default mesh meaning you can just specify a colour to make it look different. You can override if wanted by its recommended to use the parent still as that's what the rendering in the sifter knows how to render.