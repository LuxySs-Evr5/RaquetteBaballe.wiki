
# Installation

## Prerequisites
- C++17
- Allegro 5
- g++
- make
- cmake

### On Debian-based Systems
1. Install the required dependencies:
   ```sh
   sudo apt install g++ make cmake liballegro5-dev
   ```
2. Compile the project:
   ```sh
   make
   ```

### On Arch Linux
1. Install the required dependencies:
   ```sh
   sudo pacman -S gcc make cmake allegro
   ```
2. Compile the project:
   ```sh
   make
   ```


# Usage

To start the game, run the following command:
```sh
./arkanoid
```

# Game Controls

- `r` : Reset the best score and current score to 0.
- `←` : Move to the previous level.
- `→` : Move to the next level.
- `a` : Replay the current level.
- `q` : Quit the game.
- `spacebar` : Shoot a lazer when available or release the ball stuck to the racket.