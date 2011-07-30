The Nether is an important part of Minecraft - without it, players wouldn't get some of the coolest (and rarest) materials in the game, nor the chance to fight zombie pigmen and ghasts. But should Multiverse stop you from using the Nether? **Of course not!** This article explains an easy way of setting up a portal to the Nether from any Multiverse-managed world.

## Summary

* Create Nether portals like you would in single-player.
* Nether portals in world `X` look for a world called `X_nether`, and take you there if it exists.
* Redirect Nether portals by "linking" two worlds: `/mvnp link X Y`.

## What you need

You'll need to install the [Multiverse-Core](https://github.com/Herocraft/Multiverse-Core/wiki) and Multiverse-NetherPortals plugins. You will also need to be running **CraftBukkit build 1024 or newer**.

## Getting started

_Note: you may skip this section if you know how to create a standard, single-player-style portal._

Once both the Core and NetherPortals plugins are installed on your server:

1. Log in as an administrator or op.
2. Gather up at least 10 [obsidian](http://www.minecraftwiki.net/wiki/Obsidian), as well as a [flint and steel](http://www.minecraftwiki.net/wiki/Flint_and_steel).
3. Create a [portal](http://www.minecraftwiki.net/wiki/Portal) in the usual (single-player style) shape. It should have an internal size of **2 x 3** blocks and a total external size of **4 x 5** blocks.
4. Light one of the inside surfaces on fire with the flint and steel.

You should see the inside of your obsidian frame light up with purple portal tiles. Congratulations - you made a nether portal!

## Behavior

By default, nether portals behave exactly the same way they do in single player: they take you to a nether world. However, with Multiverse 2.0, there are some added features you can use to make your nether portals even better.

### Standard

When you have multiple worlds, what does it mean to go "to the nether"? With Multiverse, the nether gets interpreted following a few simple rules:

* Each world gets **its own nether** by default.
* For a world named `X`, the nether world is named `X_nether`.
* If a nether exists for a world (e.g. `X_nether` is already a world), the portal takes you there. Otherwise, **nether portals do nothing** - the plugin will not create a nether world for you.

Without any customization, that's it. Each world gets a separate nether, and those worlds behave **just like any other Multiverse world** - the only difference is that they have `_nether` at the end of their names. (Bold users can even change the suffix in the Multiverse-NetherPortals configuration file.)

### Customizing ("linking")

Inevitably, there are users who want to use Nether-style portals to teleport to other regular worlds. With Multiverse-NetherPortals, this is easy! Just link the two worlds together.

"Linking" worlds involves setting the destination of nether portals in one world (call it `X`) to another specific, usually non-nether, world (call it `Y`). To link all the Nether portals in `X` to world `Y`, run:

    /mvnp link X Y

Now, when your players step into a Nether portal in world `X`, they'll be taken to world `Y` instead of world `X_nether`. What's more: all the normal Nether options still apply, including portal auto-creation (if specified) and distance scaling.

Keep in mind that **links are not two-way**. You can link `X` to `Y`, but if `Y` isn't linked back to `X`, nether portals in `Y` will take you to `Y_nether`, not `X`.

Of course, what good would world linking be without world **un**linking? You can remove the link between `X` and `Y` by running:

    /mvnp unlink X Y

After that command, Nether portals in world `X` will once again lead to world `X_nether`.