# Star Catcher (8086 Assembly)

A simple animated game written in 8086 assembly for the emu8086-web emulator.

## How to play
- Stars fall from the top of the screen.
- Move the green bar left and right with the arrow keys (or A / D) to catch them.
- Catching a star increases your score; missing one costs a life.
- Press Q to quit.

## How to run
1. Open emu8086-web.
2. Paste the code from star_game.asm.
3. Compile, emulate, then run.
4. Click inside the emulator screen and use the keyboard.

## How it works
The main loop repeats five steps: erase the star, read the key, move the star, draw, and wait.
The screen is written directly to video memory at B800h.
