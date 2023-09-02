## Regions
Are you ready to export? Great! Now before you export your map make sure you have your regions ready.

Regions are what the game use to setup know of specific areas your map may look for, when creating new areas such as spawn points.

### List of regions possible
* **Spawns**

  `spawn_hider`

  `spawn_seeker`

  `spawn_everyone` _(optional)_

 Make sure to not have little no blocks at their lowest Y point.
 As it may heavily if not totally reduce their chances of spawning.

* **Map**

  `map_disguises`

  `map_no_interact` _(optional)_

* **Animation**
  
  `animation_seeker_play`

  `animation_seeker_f<number>`
 > Replace <number> with the number of the frame you want. Create as many instances of frames as you need, make sure to increment their numbers.

  `animation_seeker_settings` _(optional)_

If you'd like to create your animations use the following guide.

## Exporting your map

Now that you've created the required regions for your map to work, you're ready to export.

Inside of the build server use `/map export blockhunt:<name>` again replacing <name> with your map name.

Then you'll be able to find your map exported as a NBT file [here](https://build.nucleoid.xyz/nucleoid_creator_tools/export/blockhunt/map_templates/)!

### Importing into GitHub

First step is creating [your very own fork](https://github.com/NucleoidMC/BlockHunt/fork).

Now that you have your fork, navigate to the following, on your fork's equivalent.
* [Games folder](https://github.com/NucleoidMC/BlockHunt/tree/1.20/src/main/resources/data/blockhunt/games)
  
  Here you'll be adding your JSON file for your map. Here's an [example](https://github.com/NucleoidMC/BlockHunt/blob/1.20/src/main/resources/data/blockhunt/games/fort_du_perdu.json) of how your JSON file should look.

* [Maps folder](https://github.com/NucleoidMC/BlockHunt/tree/1.20/src/main/resources/data/blockhunt/map_templates)
  
  Here you'll be moving in your newly downloaded NBT file.

And finally, create a pull request to move your changes into the main folder. Here's [how to create one](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
 