<div align="center">

# 🎮 so_long

**A small 2D top-down game in C: collect everything, then reach the exit**

![C](https://img.shields.io/badge/C-4F86B0?style=flat-square&logo=c&logoColor=white)
![MiniLibX](https://img.shields.io/badge/MiniLibX-7BAFD4?style=flat-square)
![X11](https://img.shields.io/badge/X11-7BAFD4?style=flat-square&logo=linux&logoColor=white)
![42 Madrid](https://img.shields.io/badge/42-Madrid-4F86B0?style=flat-square)

<img src="assets/gameplay.svg" alt="Animation of a full game on level3.ber: the player picks up the 5 collectibles, the exit opens and the game ends with You win!!! after 49 moves" width="880" />

[🕹️ How to play](#️-how-to-play) · [🚀 Getting started](#-getting-started) · [🗺️ Maps](#️-maps) · [🧠 How it works](#-how-it-works) · [📚 What I learned](#-what-i-learned)

</div>

---

## 🕹️ How to play

Walk around the map, pick up **every collectible**, and then go to the **exit**. The exit stays closed until there is nothing left to collect.

| Key | Action |
|---|---|
| `W` / `↑` | move up |
| `A` / `←` | move left |
| `S` / `↓` | move down |
| `D` / `→` | move right |
| `Esc` or the window's ✕ | quit |

Every step prints the move counter in the terminal (`moves: 1`, `moves: 2`…). Walking into a wall doesn't count.

---

## 🚀 Getting started

**Requirements:** Linux with X11. The [MiniLibX](https://github.com/42Paris/minilibx-linux) library is included in the repo.

```bash
# Debian / Ubuntu
sudo apt install build-essential libx11-dev libxext-dev

git clone https://github.com/manuelcuesta2005/so_long.git
cd so_long
make
./so_long maps/level1.ber
```

There are **5 levels** in `maps/`, from `level1.ber` (8 × 6) to `level5.ber` (16 × 12).

---

## 🗺️ Maps

A map is a `.ber` text file where every character is one tile:

<div align="center">
<img src="assets/legend.svg" alt="Map legend: 1 wall, 0 floor, P player start, C collectible, E exit closed and open" width="880" />
</div>

```text
11111111
100000C1
1000P001
1C000001
100000E1
11111111
```
<sub>↑ `maps/level1.ber`</sub>

<details>
<summary><b>✅ Rules a map must follow</b></summary>
<br/>

| Rule | Error if it fails |
|---|---|
| the file name ends in `.ber` | `Error: Only .ber files are allowed` |
| it is a rectangle, surrounded by walls, with only `0 1 P C E` | `` Error: the map isn`t valid `` |
| every collectible and the exit can be reached | `Error: there are unattainable objects` |
| it has a player, exactly one exit and at least one collectible | `Error: missing objects in the map` |

`maps/` also has broken maps to test each error: `no_walls.ber`, `not_player.ber`, `not_exit.ber`, `not_collect.ber`, `empty.ber` and `error.ber`.
</details>

---

## 🧠 How it works

<details open>
<summary><b>🌊 Is the map playable? Flood fill</b></summary>
<br/>

Before the window opens, the game copies the map and "floods" it from the player's position, spreading to the four neighbours of every reachable tile and stopping at walls. If any `C` or `E` is still left after the flood, it can't be reached and the map is rejected.

```c
void flood_fill(char **map, int x, int y, t_game *game)
{
    if (x < 0 || x >= game->width || y < 0 || y >= game->height
        || map[y][x] == '1' || map[y][x] == 'x')
        return ;
    map[y][x] = 'x';                 // visited
    flood_fill(map, x + 1, y, game);
    flood_fill(map, x - 1, y, game);
    flood_fill(map, x, y + 1, game);
    flood_fill(map, x, y - 1, game);
}
```
</details>

<details>
<summary><b>🖼️ Drawing with MiniLibX</b></summary>
<br/>

- The textures are 64 × 64 `.xpm` images loaded once with `mlx_xpm_file_to_image`.
- After every move, the map is drawn again tile by tile.
- The exit uses a different texture once all the collectibles are taken.
- Key presses arrive through `mlx_key_hook`, and closing the window through `mlx_hook` (event 17). Both free all the memory before exiting.
</details>

---

## 🗂️ Project structure

```text
so_long/
├── src/
│   ├── so_long.c        # main: check the file name, load the map, start the game
│   ├── maps.c           # read and validate the map
│   ├── map_playable.c   # flood fill
│   ├── game.c           # window, textures and hooks
│   ├── player.c         # movement, collectibles and win
│   ├── window.c         # drawing the map
│   ├── memory.c / utils.c
├── maps/                # 5 levels + broken maps for testing
├── textures/            # .xpm sprites
├── get_next_line/  libft/  ft_printf/  mlx/
```

---

## 📚 What I learned

- 🖼️ **Graphics programming:** windows, images and an event loop with MiniLibX.
- 🎮 **Game logic:** movement, collisions, collectibles and a win condition.
- 🌊 **Flood fill:** checking that a map can be completed before playing it.
- 🧹 **Memory:** freeing every image, the map and the window on every way out.

---

## 👤 Author

<div align="center">

<a href="https://github.com/manuelcuesta2005"><img src="assets/author-manuelcuesta2005.svg" alt="Manuel Cuesta (@manuelcuesta2005)" width="400" /></a>

Made at **42 Madrid**.

</div>
