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

# Mobile Button Support (RC)
```
OPTIONS=rest_on_space
OPTIONS=number_pad:1

#$ MOBILE_BUTTON_LINE10=%KEY%|Key %KEY_ENTER%|KEt [13]|Etr [27]|ESC [32]|SPA [8]|BSP O @ %ROOM_CHAT%|RChat %PUBLIC_CHAT%|PChat %CLEAR_CHAT%|ClrChat Sy|Save #quit[13]|qui #conduct[13]|cdt
#$ MOBILE_BUTTON_LINE9=# #force[13]|foc #untrap[13]|utr #loot[13]|lot #kick[13]|kic #jump[13]|jmp #sit[13]|sit #invoke[13]|ivk #rub[13]|rub #wipe[13]|wip #pray[13]|pry #offer[13]|ofr #monster[13]|mon #ride[13]|rid #turn[13]|tun #adjust[13]*|adj #name[13]*|nam #dip[13]*|dip #enhance[13]|enh #twoweaphon[13]|twp
#$ MOBILE_BUTTON_LINE8=7|↖️ 8|↑ 9|↗️ w W T R x A P d D E
#$ MOBILE_BUTTON_LINE7=4|← .|. 6|→ c o e a r q z Z f Q t ; :
#$ MOBILE_BUTTON_LINE6=1|↙️ 2|↓ 3|↘️ i , C p _ n20s [16]|msg [24]|att
```

