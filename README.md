# Ashmore Hollow (browser build)

Play: https://desmondnmisty-bit.github.io/ashmore-hollow-web/

Phone build: https://desmondnmisty-bit.github.io/ashmore-hollow-web/mobile/

The `/mobile/` folder is a separate phone-friendly export of the same game (game 09d30b5, `ah_mobile` feature tag, built by `tools/web_mobile/build_mobile.sh`): about 49 MB to download instead of 193 MB (Compatibility renderer, no threads, 128 px world textures, 256 px buildings, simplified meshes, no normal/roughness maps, 32 kbps mono music, 3D render scale 0.8, no shadows/MSAA/glow, touch controls on by default). Turn the phone sideways for the best view.

This is a Godot 4.7.2 web export (Compatibility renderer, no threads). The first load is about 193 MB (155.5 MB game data + 37.7 MB engine). Use a desktop browser (Chrome, Edge, or Firefox). Click inside the game once to turn on sound.

The game `.pck` is split into parts under GitHub's 100 MB file limit and joined in the page loader. Source lives in the private `ashmore-hollow-godot` repository.

Build 1140 (game d23778c) adds a solid basin collider and a navigation obstacle on the town-square fountain so the player and villagers walk around it instead of through it.

Build 1139 (game 07c84f2) places the 15 Meshy image-to-3D buildings in town and the species villages (shops around the fountain, houses in their matching villages, chapel and stilt house behind the locked skeleton gates) and hangs the blacksmith cutaway, glowing rune cottage, and bull-skull stone house card dressings.

Build 1138 (game 41fbe8a) ships full Grid Placement 6.3.3, Dialogue Manager 4.2.0 with packaged villager conversations, real rigged NPC models (no capsule stand-ins), and dirt approach roads that meet the village gate without the ground blinking underneath.

Build 1131 (game d996347) rings all five species villages around the town square — Human east, Orc southeast, Demon west, Skeleton northeast, and Zombie southwest — dressed with the matching clay 3D houses, trees, fences, schools, and Album 2 buildings. Skeleton and Zombie stay behind locked "COMING SOON by Dark Logic Studios" gates. Floating Label3D name tags that sat on top of every roof have been removed.

Build 1134 (game 012b84c) adds 16 retextured north-woods raid looks (Scout through Elite) and visible handheld weapons for raiders, town villagers, and the player. Variant textures and weapon GLBs load lazily when a raid starts, so Move In stays deferred and WebGL-safe.
