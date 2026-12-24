# Human Studio outfits

**[Open the gallery →](https://buicongnguyen.github.io/human-studio-outfits/)**

[![Outfits of the library, worn by the characters of Human Studio](cover.webp)](https://buicongnguyen.github.io/human-studio-outfits/)

24 free outfits for the characters of [Human Studio Community](https://github.com/buicongnguyen/human-studio-community), a 3D character editor that runs in the browser.

## Wear one

1. Open the gallery and choose **Try it on**, or open the [editor](https://buicongnguyen.github.io/human-studio-community/) and go to **Character → More outfits**.
2. The editor downloads only the outfit you pick, between 0.3 and 2.1 MB. It then stays in your browser and also works offline once the character is loaded.
3. The outfit follows the body sliders and all motions, and is part of picture, video, GLB and VRM files.

## What is in here

| File | Content |
|---|---|
| `library.json` | The list that the gallery and the editor read |
| `<id>.outfit` | One outfit: garments, textures, skin weights and credits |
| `<id>.webp` | Its picture, 480 × 600 |
| `CREDITS.md` | Author, license and source of every garment |

An `.outfit` file is made for Human Studio and does not open in other programs. To use an outfit elsewhere, wear it in the editor and save a GLB or VRM file.

## How they are made

The scripts are in the [Human Studio Community repository](https://github.com/buicongnguyen/human-studio-community/tree/main/tools/costume): `outfits.json` holds the recipes, `outfits.py` makes the outfits and `library.mjs` writes the list and the credits. The script refuses a garment unless both its download page and the file itself name CC0 or CC-BY.

## License

The garments keep the licenses of their authors, CC0 or CC-BY. **If you share something made with a CC-BY garment, name its author.** [CREDITS.md](CREDITS.md) lists them all. The pictures also show the characters of Human Studio Community, which have [their own terms](https://github.com/buicongnguyen/human-studio-community/blob/main/ASSET_LICENSE.md).
