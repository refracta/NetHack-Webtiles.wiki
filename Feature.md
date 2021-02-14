# Play Feature
Space(' ') + Chat: Public Chat
Chat: Room Chat

F8: Terminal toggle 
F9: Zoom tile

# Tile Support (RC)
```
#$ DEFAULT_TILE_NAME = <TileName>
<TileName>: Absurd-64x64, DawnHack-32x32, Geoduck-30x50, NetHack-32x32, NethackModern-128x128, Nevanda-32x32, Nevanda-64x64
```
# Font Change (RC)
```
#$ EXPERIMENTAL_FONT_PATCH = true
```

# Custom Tile Support (RC)
```
#$ CUSTOM_TILE_FILE_PATH = <TILE URL>
// Access-Control-Allow-Origin * needed
#$ CUSTOM_TILE_DATA = {"tileWidth": 32, "tileHeight": 32, "tileName": "User Tile Name", imageWidth: <tileImageWidth>, imageHeight: <tileImageHeight>}
```

