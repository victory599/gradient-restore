# Gradient Restore

[![简体中文](./.github/badges/zh-CN.svg)](./README.md) [![English](./.github/badges/en.svg)](./README.en.md)

Arrange the tiles into a smooth gradient. Either direction counts. Each round tests just one aspect of color — **hue**, **saturation**, or **lightness**.

Download [index.html](./index.html) and open it in your browser to play offline. The game starts in Simplified Chinese or English based on your browser language. Use the language button at the top right of the home screen to switch. Your browser remembers your choice.

Follow the colors from turquoise to magenta. **Which two neighboring tiles are out of order?**

![A desktop hue puzzle with eight tiles ranging from turquoise to magenta](docs/images/hue-en.png)

## How to play

1. Select **Start** to cycle through all three skills in **Mixed** mode. To focus on one, open the mode menu first and choose **Hue**, **Saturation**, or **Lightness**.
2. Drag a tile with your mouse or finger. With a keyboard, press `Tab` to select a tile, then use `←` or `→` to move it.
3. Select **Check**. If you got it right, the game shows your time and advances automatically. Otherwise, compare your tiles with the correct order below, then select **Next**.

| Tiles 4 and 5 are swapped | From dark to light |
| :---: | :---: |
| ![Two misplaced tiles outlined on a phone, with the correct order underneath](docs/images/review-en.png) | ![A correctly ordered lightness gradient and the time taken to solve it](docs/images/lightness-en.png) |

## Difficulty and progress

The game adjusts the color difference separately for each skill. A correct answer makes neighboring colors harder to tell apart next time. A mistake makes them easier to distinguish.

Every two correct answers in a row add a tile. Every two misses in a row remove one. Each round has 4 to 8 tiles.

There’s no time limit, and you can pause at any time. Your browser saves your difficulty, level, and streaks locally. Select **Reset progress** on the home screen to start over without changing your language.
