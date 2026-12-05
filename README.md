# Yura Mono

Yura Mono is a custom build of the Iosevka typeface designed to balance technical code legibility with a softer, humanist feel. It combines rounded geometric curves and a generous x-height with distinct character shapes for comfortable reading and programming.

## Features

* **High Character Distinction:** Built with single-story a and g, hooked l, and a slashed 0 to prevent confusion between similar glyphs (I, l, 1, 0, O).
* **Comfortable Proportions:** Features a slightly wider stance and open counters that keep dense blocks of code airy and easy to scan.
* **Complete Weight Spectrum:** Includes weights ranging from Thin to Heavy, along with matching Italic cuts.
* **Coding Ligatures:** Retains Iosevka's programming ligatures and symbol alignment for modern code editors and terminals.

## Font styles included

Thin, Extralight, Light, Regular, Medium, Semibold, Bold, Extrabold, Black (with added italics).


# Installation


## Windows

1. Download the latest release archive from the Releases tab and extract it.
2. Select the .ttf or .otf font files you want to install.
3. Right-click the selected files and choose Install (or Install for all users).

## macOS

1. Download and extract the latest release archive.
2. Double-click the font files to open them in Font Book.
3. Click Install Font.

## Linux

1. Download and extract the font files.
2. Copy them to your local fonts directory:bash
mkdir -p ~/.local/share/fonts/YuraMono
cp *.ttf ~/.local/share/fonts/YuraMono/
Use code with caution.
3. Refresh your font cache:bash
fc-cache -fv
Use code with caution.

# Editor Configuration


## Visual Studio Code

Add the following to your settings.json file:
```
{
  "editor.fontFamily": "'Yura Mono', monospace",
  "editor.fontLigatures": true
}
```

___

*Yura Mono is a derivative build of Iosevka and is licensed under the SIL Open Font License 1.1. See the LICENSE file for details.*
