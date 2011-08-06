If you're looking for the [Multiverse-core](https://github.com/Herocraft/Multiverse-Core/wiki/Command-Reference) or [Multiverse-Portals](https://github.com/Herocraft/Multiverse-Portals/wiki/Command-Reference) Command References, click the links!
## <a name="top"></a>Index
1. [[Introduction|Command-Reference#intro]]
1. [[Link Command|Command-Reference#link]]
1. [[Unlink Command|Command-Reference#unlink]]
1. [[Show Links Command|Command-Reference#list]]

## <a name="intro"></a>Introduction
For a complete reference on how to read this page, please refer to the [Multiverse-Core Command Reference Intro](https://github.com/Herocraft/Multiverse-Core/wiki#intro)

The biggest difference with these commands is the __base__ command will be `/mvnp` rather than `/mv`. This is so you can determine which plugin a command belongs to. `/mvnp` comes from __M__ulti__v__erse-__N__ether__P__ortals. If you want to see the in-game help for only the NetherPortals commands, you can type: [`/mv help mvnp`](https://github.com/Herocraft/Multiverse-Core/wiki/Command-Reference#help)

## <a name="link"></a>Link Command
#### Description:
Sets the destination world of nether portals in another
#### Usage:
`/mvnp link [FROM_WORLD] {TO_WORLD}`
#### Example:
`/mvnp link world_nether`
`/mvnp link Hell Sky`
`/mvnp link "Spaced World" "Spaced Hell World"`
#### Aliases:
`/mvnp link ...`   
`/mvnpl ...`   
`/mvnplink ...`
#### Permission:
`multiverse.netherportals.link`
#### Details:
The link command allows you to basically set the destination of nether portals in a certain world. This will set ALL portals in the `FROM_WORLD` to the `TO_WORLD`. If a `FROM_WORLD` is not specified, the current world is used. The console requires both parameters.

This will **override** the standard [[Multiverse-NetherPortals config]].

[[Back to Top|Command-Reference#top]]

## <a name="list"></a>Unlink Command
#### Description:
Removes a NetherPortal world link
#### Usage:
`/mvnp unlink [FROM_WORLD]`
#### Example:
`/mv unlink`
`/mv unlink world`
#### Aliases:
`/mvnp unlink ...`   
`/mvnpu ...`   
`/mvnpunlink ...`
#### Permission:
`multiverse.netherportals.unlink`
#### Details:
The Unlink command is basically the opposite of the [[Link Command|Command-Reference#link]]. It allows you to remove the links you created there without ever having to touch a config file. It obviously will not let you remove links that do not exist. It only takes the `FROM_WORLD`.

Let's say you have the portals in `world` linked to `world_sky`, like this: `world -> world_sky`. If you wanted to remove this link, you would simply type `/mvnp unlink world` or if **you** were standing in `world` you could just type `/mvnp unlink` and that will unlink the current world.

[[Back to Top|Command-Reference#top]]

## <a name="list"></a>Show Links Command
#### Description:
Displays all Nether Portal Links that exist.
#### Usage:
`/mvnp show [PAGE #]`
#### Example:
`/mvnp show`
`/mvnp show 2`
#### Aliases:
`/mvnp show ...`   
`/mvnps ...`   
`/mvnpshow ...`   
`/mvnp list ...`   
`/mvnpli ...`   
`/mvnplist ...`
#### Permission:
`multiverse.netherportals.show`
#### Details:
This command simply displays your portal links. This is an easy way of verifying that you have the correct flow set. The output will simply show you where each world will take a user when they build a portal there:

    world -> world_nether
    world_nether -> world_sky
    world_sky -> world

If this value is NOT set, for a given world, NetherPortals will first try spawning a user with it's predefined rules (if the world is WORLD\_nether it'll try to spawn in WORLD and vice versa). If those fail, it will follow notch's portal rules, which can cause unexpected things. If you want the most control, make sure EACH of your worlds show s up on the left side. You CAN link multiple worlds to the same world like this:

    world -> world_nether
    world_nether -> world
    world_sky -> world
    
This setup will make all portals in `world` go to `world_nether` and all portals in `world_nether` AND `world_sky` will go to world.

[[Back to Top|Command-Reference#top]]