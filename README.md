# Space Trader

A turn-based space trading game for the Windows console, in the spirit of roguelikes and classic trading games. You captain a small freighter in the year 2336. You hop between 25 real nearby star systems, buy low, sell high, and run delivery contracts against the clock, all while keeping an eye on your fuel.

The whole interface is drawn with box-drawing characters straight to the Windows console. A small custom terminal UI layer (`termui`) handles the rendering, so the game has no dependencies beyond the Win32 API.

## Gameplay

You start at Sol with **2,500 credits**, **40/60 fuel**, a **40-unit cargo hold** and nothing to haul.

### Travel
- **Galaxy map.** A 45×30 grid with 25 real star systems near Sol (Alpha Centauri, Barnard's Star, Tau Ceti, Sirius, 61 Cygni and more), placed roughly by their real positions.
- **FTL jumps** move you up to 3 cells, cost 3 fuel, and take a week. Jump to a target farther away and you move 3 cells toward it. You can end a jump in deep space, between systems.
- **System map.** Each system has a 40×20 map with points of interest: a Prime planet, Highport Station and the Outer Belt outpost. Sol also has Luna Yard.
- **Sublight jumps** inside a system move you up to 6 cells, cost 1 fuel, and also take a week.
- Run your tank dry far from a market and you're stuck, so plan routes with fuel in mind.

### Trading
Each point of interest runs its own market for six goods: **Food, Water, Ore, Fuel, Electronics and Meds**. Prices follow the type of place:

| Place | Cheap | Expensive |
|---|---|---|
| Planets | Food, Water | Ore, Fuel |
| Stations | Fuel, Electronics | — |
| Outposts | — | Meds, Fuel |

Prices also vary from market to market, so the same good can be worth noticeably more one jump away. Fuel is bought and sold at the market too, and it doesn't take up cargo space.

### Contracts
- Every time you dock, the local board posts 0–3 delivery contracts.
- A contract names the good, the amount (3–12 units), the destination station, the reward and a deadline in weeks.
- Rewards grow with the amount and the distance.
- Dock at the destination with the goods in your hold to collect the reward automatically.
- **Miss the deadline and you pay the reward as a penalty**, so don't take on more than you can deliver.

## Controls

| Key | Galaxy / System map | Market | Missions page |
|---|---|---|---|
| Arrows / WASD | Move cursor | Select good | Select contract |
| Enter | Jump to cursor | Buy or sell one unit | Accept contract |
| Space | Open market (System map) | — | — |
| Tab | Switch Galaxy ↔ System | Toggle Buy / Sell | — |
| Q / Backspace | — | Leave market | Back to Status |
| N | — | — | Decline contract |
| E | Cycle sidebar: Status → Cargo → Missions | | |
| L | Clear log | | |
| Esc | Quit | | |

Maximize the console window before you press Enter on the start screen, because the layout sizes itself to the window.

## Building and running

**Prebuilt:** download `SpaceTrader.exe` from the [Releases](https://github.com/C0nfused-Engineer/SpaceTrader/releases) page and run it in Windows Terminal or Command Prompt.

**From source:** you need a C++17 compiler on Windows (MinGW-w64 or MSVC).

```sh
g++ -std=c++17 -O2 main.cpp termui.cpp -o SpaceTrader.exe -static
```

With MSVC:

```bat
cl /std:c++17 /EHsc /O2 main.cpp termui.cpp /Fe:SpaceTrader.exe
```

The game uses the Win32 console API (`windows.h`), so it only builds and runs on Windows.

## Project structure

```
main.cpp     Game state, galaxy and markets, travel, contracts, rendering of each panel, main loop
termui.h     Console canvas, layout and input interface
termui.cpp   Win32 console implementation: drawing, boxes, resize handling, key mapping
```

The screen is split into four panels: the HUD across the top, the map, a sidebar (Status, Cargo or Missions), and a message log. Input is read one key event at a time and mapped to actions. Each action updates the `GameState`, and then the screen is redrawn.

Markets are generated from a hash of a per-run seed, so each new game has different prices and contracts.

## Current state

This is **Stable Build 0.1**. The trading, travel and contract loop is complete and playable. These features aren't in yet:

- No end condition. There's no win goal and no game over; you play until you quit.
- No save and load.
- Market prices and stock are fixed for the run. Your trades don't move prices or use up stock.
- Crew is tracked but has no effect yet.
