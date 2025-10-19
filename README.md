# Hand of Evil
Xcursor theme based on **Dungeon Keeper II** in-game cursors.

You can see how **default**, **pointing hand** (it appears when you hover the mouse over a hyperlink, for example) and **wait** (hourglass) cursors look like. 

*Please note, that gif images suffer some loss of the quality, especially for semitransparent gradient transitions.*

![left_ptr](previews/left_ptr.gif) ![pointing_hand](previews/pointing_hand.gif) ![wait](previews/wait.gif)

The complete list of preview images can be found [here](previews.md).

## License

I asked Electronic Arts for the permission to create and share this theme and they answered:
>We cannot provide you with express permission; however, based on what you describe, we do not object to the use of our assets in this manner.

## Installation

### Linux (Xcursor format)

You can find the package ready for the installation in Gnome, KDE and other desktop environments in [releases section](https://github.com/Grief/hand-of-evil/releases).

The package is uploaded to [opendesktop.org](http://opendesktop.org/content/show.php/Hand+of+Evil?content=175746) (opendekstop.org is reconstructing, so here is the link to [gnome-look.org](https://www.gnome-look.org/p/999427/)) as well, so you can install it from there, e.g. if you use KDE, open `System Settings`, navigate to `Cursor Theme`, click `Get New Theme...` button, search for `Hand of Evil` and install it.

### Windows (.cur/.ani format)

Windows-compatible cursor files can be generated using the build script (see Customization section below). After generation:

1. Navigate to the `hand-of-evil-windows` directory
2. Right-click on each `.cur` or `.ani` file and select "Install"
3. Or manually copy files to `C:\Windows\Cursors\` and configure via Mouse Properties in Control Panel

## Customization

You can build the installable package by yourself, if you want.

### Prerequisites

**Linux:**

- ImageMagick (`convert` command)
- xcursorgen (part of x11-apps package)

**Windows:**

- Node.js 14+
- ImageMagick 7+ (for image processing)
- WSL with Ubuntu (for xcursorgen)
- Python 3.7+ with `win2xcur` package (`pip install win2xcur`)

### Building

Clone the repository and run the TypeScript build script:

```bash
git clone https://github.com/Grief/hand-of-evil.git
cd hand-of-evil
npm install
```

**Generate Linux xcursor theme:**

```bash
npx ts-node hand-of-evil.ts xcursor
```

**Generate Windows cursor theme:**

```bash
npx ts-node hand-of-evil.ts windows
```

**Generate GIF previews:**

```bash
npx ts-node hand-of-evil.ts gif
```

You can modify `hand-of-evil.json` file to apply changes you desire to the theme.
