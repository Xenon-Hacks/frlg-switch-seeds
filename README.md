# FireRed and LeafGreen title-screen seeds for Nintendo Switch 1 & 2

Every title-screen seed for the English Switch releases of **Pokémon FireRed and LeafGreen**: all 65,536 seeds in each game. Most can be reached in several ways, 11 on average.

## What decides the seed

- the frame on which you press the button at the title screen
- the Sound and Button Mode saved in the game's options
- the button: A, START, or L (L only with Button Mode L=A)
- whether you **tap** the button or **hold** it until the screen changes. This matters: the two give different seeds.

## Files

`leafgreen/` and `firered/` hold 151 tables, 107,670 rows in all, named `<game>-title<NN>-<tap|held>.csv`.

- **title NN** is which showing of the title screen it is. If you press nothing, the intro and the title screen repeat. 01 is the first time it comes up, and the one most people want.
- **tap / held** is how the button is pressed.

Each file has two header rows, then one row per frame:

| Column | Meaning |
|---|---|
| Seed index | the row number, from 0 |
| Seed Time (1/16) GBA Frames | when to press, in the unit Ten Lines uses |
| the other 14 columns | the seed for each Sound / Button Mode / button. An empty cell means that setting has no entry for that frame |

`second-button-ways.csv` covers the last seeds, fewer than one in a hundred, that need a second, exactly timed B press: 190 in FireRed and 158 in LeafGreen. It lists up to five ways for each. They are hard to do by hand.

`ten-lines-bin/` holds the first title screen again in the binary form Ten Lines uses for its Switch lists. Later title screens are left out there, because their times are too big for the 2 bytes that form has for them. Use the CSV files for those.

## How complete they are

- **1st title screen:** complete. Every frame, setting and button, tapped and held.
- **2nd to 11th:** complete, except for ten single cells that are empty. For tapped A and L, these tables repeat the START column: on the first title screen a tap gives the same seed with A, START and L on every frame, and four later tables, checked in full, showed the same.
- **12th to 40th:** only a few rows each, for seeds that are hard to reach any other way.

The title screen keeps coming back, so there is no end to the ways. These lists stop where the wait gets too long to be useful.

## About the times

- `Seed Time` is calculated from the frame, not measured, and lined up with the first row of Ten Lines' LeafGreen list. Over that list it differs by 9 units at most, about half a frame.
- To get the game's own frame number: `frame = 1724 + (Seed Time - 23380) / 15.92733`, rounded. In the `title01` files that is simply `1724 + Seed index`.
- The time your console takes to open the game is not included. It differs between consoles, so calibrate your timer as usual.

## How they were checked

- **Against Ten Lines:** all 9,750 seeds in its published LeafGreen list for the Switch, which covers four settings, are in `leafgreen-title01-held.csv`. In the Stereo / LR / A column, the last 266 of them sit one or two rows later here, because that column of the published list skips two frames.
- **On consoles:** a sample was confirmed on real consoles: LeafGreen on Nintendo Switch and Nintendo Switch 2, and FireRed on Nintendo Switch. If an entry looks wrong, please open an issue.

Only the English releases are covered. Other languages can have different seeds.

## Credits

- **[Ten Lines](https://github.com/lincoln-lm/ten-lines)** by Lincoln (lincoln-lm). Its published Switch lists are what these were checked against, and the files follow its layout. No Ten Lines code is used.
- The Pokémon RNG community, whose years of published research made this possible.

## License

MIT, see `LICENSE`. Use the lists in your own tools; a mention is welcome.

This is a fan project. It is not affiliated with, endorsed or sponsored by Nintendo, GAME FREAK or The Pokémon Company. Pokémon and the names of the games are trademarks of their owners. No game code is included.
