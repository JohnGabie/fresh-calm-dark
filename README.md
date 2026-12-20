# calm-dark

A calm dark theme for the [Fresh](https://github.com/sinelaw/fresh) editor: soft, low-contrast chrome, a muted comment colour, and the editor, status bar, tabs and file explorer all on your terminal's own background (`"Default"`), so a transparent or custom terminal background shows through.

![calm-dark: a TypeScript file and the file explorer with git status colours](screenshots/typescript-explorer.png)

![calm-dark: a Python file](screenshots/python.png)

The screenshots show a terminal with a translucent background over a gradient. The `M` and `U` marks are Fresh's git badges.

It **extends Fresh's built-in `flat` theme** (`"extends": "builtin://flat"`) and only overrides what is listed in `calm-dark.json`. Everything else comes from `flat`.

## Install

In Fresh, open the command palette (`Ctrl+P`), run **Package: Install from URL**, and paste the repository URL (or a local folder holding `package.json`). Then pick `calm-dark` in **Select Theme**.

Or copy `calm-dark.json` into `~/.config/fresh/themes/` and select `calm-dark`.

Tested on Fresh 0.5.13.

## Known limit

In **Review Diff**, the STAGED and UNSTAGED divider rows take their text colour from the editor background. With a transparent background they can be hard to read.

## License

MIT
