# ASCII Flowers 3D

Two 3D scenes drawn entirely with text characters. Each one is a single HTML file: plain JavaScript and a canvas, no libraries, no images, nothing to install.

| Sakura at night | Lilies |
|---|---|
| ![ASCII Sakura 3D](media/sakura.gif) | ![ASCII Lilies 3D](media/lilies.gif) |
| [Live demo](https://denisbitpro1993.github.io/ascii-flowers-3d/sakura/) · [code](sakura/index.html) | [Live demo](https://denisbitpro1993.github.io/ascii-flowers-3d/lilies/) · [code](lilies/index.html) |

## Run it

Download the repo and double-click `sakura/index.html` or `lilies/index.html`. It works offline in any modern browser.

- **Sakura:** drag to rotate, tap to shake the tree, pinch or mouse wheel to zoom, "Rebuild" to grow it again.
- **Lilies:** drag or use the arrow keys to rotate.

## How it works

The flowers are built from math in 3D (stems, petals, leaves). Every frame the points are projected onto a grid of text cells, and each cell gets a character and a color by depth and light. The whole scene is code: open the file in any text editor and read it.

## More

- Make your own ASCII videos: [asciistudio.art](https://asciistudio.art)
- Instagram: [@denis.ascii](https://www.instagram.com/denis.ascii/)

## License

Free for personal use and learning. If you post a video, a screenshot or your own version, please credit **@denis.ascii**. Not for resale, and please keep the author notice in the code. See [LICENSE](LICENSE).
