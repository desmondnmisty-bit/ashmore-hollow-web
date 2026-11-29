# Ashmore Hollow (browser build)

Play: https://desmondnmisty-bit.github.io/ashmore-hollow-web/

This is a Godot 4.7.2 web export (Compatibility renderer, no threads). The first load is about 128 MB (90.7 MB game data + 37.7 MB engine). Use a desktop browser (Chrome, Edge, or Firefox). Click inside the game once to turn on sound.

The game `.pck` is split into parts under GitHub's 100 MB file limit and joined in the page loader. Source lives in the private `ashmore-hollow-godot` repository.

Build 1129 (game fe4e9ac) adds the 16 new Meshy primary characters (Flower, Five, Heart, Self, Fin and the human, orc, demon, and skeleton neighbors) and the four raid enemies (wood sprite, imp, shield warrior, water elemental), all rigged with idle, walk, and run. Enemies spawn from the north woods on raid nights and are not town villagers.
