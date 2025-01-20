
# Installation

## Prerequisites

- C++20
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


### On Windows

1. **Install MinGW**:
   - Download MinGW from [MinGW-w64](https://www.mingw-w64.org/) or use a package manager like [MSYS2](https://www.msys2.org/).
   - Ensure that `g++`, `make`, and `cmake` are installed and added to your system `PATH`.

2. **Install Allegro**:
   - Using MSYS2, install Allegro with the following command:

    ```sh
     pacman -S mingw-w64-x86_64-allegro 
    ```

    - Verify that the necessary files are in the correct locations (`include` for headers, `lib` for libraries).

3. **Compile the Project**:
   - Open the MSYS2 MinGW terminal or CMD (if the `PATH` is set correctly), navigate to the project directory, and run:
    
    ```sh
     make
    ```

## Usage

After compilation, the executable will be available in the project root directory. For `Linux`, run the game with:

```sh
./raquette-baballe
```

For `Windows`, run the game with:

```cmd
raquette-baballe.exe
```

# Game Controls

- `r` : Reset the best score and current score to 0.
- `←` : Move to the previous level.
- `→` : Move to the next level.
- `a` : Replay the current level.
- `q` : Quit the game.
- `spacebar` : Shoot a lazer when available or release the ball stuck to the racket.