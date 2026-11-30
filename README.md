# Ashmore Hollow (browser build)

Play: https://desmondnmisty-bit.github.io/ashmore-hollow-web/

This is a Godot 4.7.2 web export (Compatibility renderer, no threads). The first load is about 165 MB (126.7 MB game data + 37.7 MB engine). Use a desktop browser (Chrome, Edge, or Firefox). Click inside the game once to turn on sound.

The game `.pck` is split into parts under GitHub's 100 MB file limit and joined in the page loader. Source lives in the private `ashmore-hollow-godot` repository.

Build 1138 (game 41fbe8a) ships full Grid Placement 6.3.3, Dialogue Manager 4.2.0 with packaged villager conversations, real rigged NPC models (no capsule stand-ins), and dirt approach roads that meet the village gate without the ground blinking underneath.

Build 1131 (game d996347) rings all five species villages around the town square — Human east, Orc southeast, Demon west, Skeleton northeast, and Zombie southwest — dressed with the matching clay 3D houses, trees, fences, schools, and Album 2 buildings. Skeleton and Zombie stay behind locked "COMING SOON by Dark Logic Studios" gates. Floating Label3D name tags that sat on top of every roof have been removed.

Build 1134 (game 012b84c) adds 16 retextured north-woods raid looks (Scout through Elite) and visible handheld weapons for raiders, town villagers, and the player. Variant textures and weapon GLBs load lazily when a raid starts, so Move In stays deferred and WebGL-safe.
