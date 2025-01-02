
# Creating Levels

You can create unlimited levels. Place level files in the `ressources/levels` directory as `.txt` files with numeric filenames (e.g., `1.txt`, `2.txt`).

## File Format
Each line in the file specifies a brick using the following format:
1. **X-coordinate**: Position of the brick's center on the x-axis.
2. **Y-coordinate**: Position of the brick's center on the y-axis.
3. **Color**: Specify the color (see available options below).
4. *(Optional)* **Bonus**: Define a bonus that drops when the brick is destroyed.

### Available Colors
- `defaultBrick`
- `white`
- `orange`
- `cyan`
- `green`
- `red`
- `blue`
- `magenta`
- `yellow`
- `silver`
- `gold`

### Available Bonuses
- `None`
- `SlowDown`
- `ExtraLife`
- `WideRacket`
- `StickyRacket`
- `SplitBall`
- `Lazer`