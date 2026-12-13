# toolsh

Set of custom bash tools I use regularly. Some of the scripts here depend on my [dotfiles](https://github.com/vinayprograms/dotfiles) repository, specifically `.gtdrc` file.

## Omarchy desktop restore

`restore-omarchy` restores the previous snapshot at Hyprland login and keeps it up to date in the background. `restore-omarchy preview` shows what would be saved now, including terminal geometry and supported Crush launch flags such as `-y`, `-yy`, and `--normal`. No manual save is required. Snapshots may contain local paths and flag values; do not share or commit them.

Foot and Ghostty windows recover their working directories, saved Crush conversations, and window positions. On Dwindle workspaces made up of supported terminals, this also recreates nested splits and their proportions. Other tiled layouts fall back to reopening terminals without replaying split geometry. Chromium uses its own tab restore. This does not recover terminal scrollback, in-flight commands, terminal-internal tabs or splits, or permission modes changed only inside Crush.

## Unfinished

The ones listed below are unfinished. Please use them at your own risk.

1. `zetize` - Take a large markdown file and split it into smaller zettels. Currently, this is a WIP. 
