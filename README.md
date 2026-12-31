[https://garipovroma.github.io/madp1g](https://garipovroma.github.io/madp1g)

[![madp1g waves, runs, jumps and looks around.](docs/madp1g-hd.gif)](https://garipovroma.github.io/madp1g)

![Asking madp1g to fit a line in Python, followed by a separately computed fit on 48 random samples](docs/fit-hd.gif)

## Use madp1g in Codex CLI

Codex CLI 0.180.0 expects a 1536 × 1872 sprite sheet. The first nine rows of `madp1g-sheet.png` contain all the animations it uses. The commands below copy those rows and leave the original PNG untouched.

Idle runs at 6 FPS. All other animations run at 10 FPS. Open [the animation gallery](madp1g-preview.html) locally to preview them.

On macOS or Linux, install ImageMagick 7 and run these commands from the repository root. They stop if the `madp1g` directory already exists.

```sh
pets="${CODEX_HOME:-$HOME/.codex}/pets"
magick identify madp1g-sheet.png > /dev/null &&
  mkdir -p "$pets" &&
  mkdir "$pets/madp1g" &&
  magick madp1g-sheet.png -crop 1536x1872+0+0 +repage "$pets/madp1g/spritesheet.png" &&
  cp pet.json "$pets/madp1g/pet.json"
```

Start `codex` in a terminal that supports Kitty graphics or Sixel, or in iTerm2 3.6 or later. Enter `/pets madp1g` to select the pet. Use `/pets` to open the picker or `/pets off` to hide it.
