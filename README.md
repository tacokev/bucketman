# Bucketman

A 2D pixel platformer made in Godot 4.8. A kid, a bucket and two fists against Normal Man and his minions.
Three chapters, 16 levels, each with a door at the end and a gold time to beat. The last one is a stealth escape: hide in a box, avoid torches and cameras, and knock guards out from behind. Walk up to a house to see inside it, and look for caves behind walls of earth.

Move: arrows or WASD. Jump: Z or Space. Punch: Shift, X or J (hold Up for an uppercut). Pause: Esc or P. Gamepad and touch work too.

Uppercut: C (Y on a controller). Ground pound: Down in mid-air. Hide in the prison: hold Down. Scenery is painted by `source/paint.py` into `art/` (needs numpy and Pillow); characters are drawn in `scripts/world.gd`. Levels are in `scripts/level.gd`, and `source/audio.py` makes all the music and sounds.
Font: Press Start 2P (SIL OFL, see `fonts/OFL.txt`).
Chapter 3 goes to space, and every level plays differently: a rocket shooter (`scripts/flight.gd`), low gravity, a ride on Buddy, flipping gravity, and a last battle with the moon.
Hidden stickers (look for cracks in the floor) and marbles unlock new looks for the bucket.
