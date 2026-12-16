# Spek - Acoustic Spectrum Analyser

Spek generates a spectrogram for the input audio file.

This page is the user's guide. It is converted from the `spek(1)` manual page that ships with the source code (version 0.8.5).

## Synopsis

```
spek [OPTION ...] [FILE]
```

## Options

| Option | Description |
|---|---|
| `-h`, `--help` | Output the help message then quit. |
| `-V`, `--version` | Output version information then quit. |

## Keybindings

On OS X use the Command key instead of Ctrl.

### Menu

| Key | Action |
|---|---|
| `Ctrl-O` | Open a new file. |
| `Ctrl-S` | Save the spectrogram as an image file. |
| `Ctrl-E` | Show the preferences dialog. |
| `F1` | Open the online manual (this page) in the browser. |
| `Shift-F1` | Show the about dialog. |

### Spectrogram

| Key | Action |
|---|---|
| `c`, `C` | Change the audio channel. |
| `f`, `F` | Change the DFT window function. |
| `l`, `L` | Change the lower limit of the dynamic range in dBFS. |
| `p`, `P` | Change the palette. |
| `s`, `S` | Change the audio stream. |
| `u`, `U` | Change the upper limit of the dynamic range in dBFS. |
| `w`, `W` | Change the DFT window size. |

## Files

`~/.config/spek/preferences` is the configuration file for Spek, stored in a simple INI format.

## Authors

Alexander Kojevnikov <alexander@kojevnikov.com>. Other contributors are listed in the `LICENCE.md` file distributed with the source code.

## Distribution

The original Spek may be downloaded from <https://www.spek.cc>. This fork is at <https://github.com/viking1304/spek>.
