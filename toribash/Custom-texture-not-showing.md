# Custom textures not showing up / showing up white

yeah this happens a lot whenever you mess with texture packs or grab a random .tga off the forums. usually your tori either loads completely white, blurry as hell, or just reverts to default.

## quick checks first
before reinstalling the game or anything, check these:

1. **file format & size**

   toribash is picky about textures. make sure they're actually `.tga` (not a renamed `.png` or `.jpg`) and that the resolution is a power of 2 (`128x128`, `256x256`, `512x512`). if it's some weird size like `500x500`, OpenGL usually refuses to render it and you get a white mesh.

2. **wrong folder**

   if you're on the steam version, double check you dropped them in the actual game folder (`steamapps/common/Toribash/custom/<your_username>/`) and not an old standalone folder left on your PC.

3. **cfg settings**

   open `default.cfg` in notepad and check if these got toggled off:

   ```text
   textures 1
   ```

   if it's set to `0`, no custom textures will load at all. you can also just type `/opt textures 1` in-game.

4. **old cached textures**

   sometimes the game gets stuck loading a broken copy from before. close toribash, delete the broken files from `custom/<your_username>/`, relaunch, and let it re-download from the server (or re-drop the clean `.tga` files).

if only *one* body part is white (like head or chest), that specific file is almost always corrupted or saved with the wrong compression in photoshop/gimp. re-export it as uncompressed 24-bit or 32-bit `.tga` and it should fix itself.
