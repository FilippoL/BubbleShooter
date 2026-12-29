# BubbleShooter

Remake of the old Bubble Trouble, written in C++ with SDL2 (2017). It has a normal mode, an arcade mode and high score tables. Move with the left and right arrows, shoot with `Tab`, `P` pauses, `Esc` leaves.

Status: finished student project, not maintained.

## Building

Windows only (`windows.h`). Needs SDL2, SDL2_image, SDL2_mixer, SDL2_ttf and GLM. The repository has no project file or build script, and the `Assets/` folder referenced by `Settings.txt` is not committed, so it cannot be run from a clone as it is.

## Layout

- `Main.cpp`, `Game.*`: entry point and main loop
- `*State.*`, `NormalMode.*`, `ArcadeMode.*`: screens and modes
- `Player.*`, `Ball.*`, `Bullet.*`: game objects
- `Settings.txt`: asset paths and tuning values

## Credits

Makes use of the SDL library and of the Handmade engine by Karsten Vermeulen, whose file headers allow free use and changes. For questions about the engine:

- Web: karstenvermeulen.com
- Email: djkarstenv@gmail.com
- Twitter: @KarstensCorner

## Licence

[GPL-3.0](LICENSE)
