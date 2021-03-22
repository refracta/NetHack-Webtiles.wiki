# Desktop Feature

 > Space(' ') + Chat: Public Chat

![](https://user-images.githubusercontent.com/58779799/111530009-292bf680-87a6-11eb-9378-e91b6e0dbf3d.gif)

 > F8: Terminal toggle 

![](https://user-images.githubusercontent.com/58779799/111531482-f08d1c80-87a7-11eb-80a5-6960245536b4.gif)

 > F9/F10: Zoom tile

![](https://user-images.githubusercontent.com/58779799/111531480-ef5bef80-87a7-11eb-9a6d-21d058807a6d.gif)

 > F12 / ESC

Focus/Defocus chat input

 > '<', '>'

Scroll webtile menu

# Mobile Feature
 > Pinch Zoom / Swipe Scroll

![](https://user-images.githubusercontent.com/58779799/111532286-d6077300-87a8-11eb-9530-ad994fbf46ed.gif)



# WebRC
WebRC is RC syntax used to control web functions.

It always starts with `#$`

## Tile Support
```
#$ DEFAULT_TILE_NAME = <TileName>
<TileName>: Absurd-64x64, DawnHack-32x32, Geoduck-30x50, NetHack-32x32, NethackModern-128x128, Nevanda-32x32, Nevanda-64x64
```
![](https://user-images.githubusercontent.com/58779799/111670796-951c6680-885b-11eb-87db-356f4a40b23f.gif)

## Custom Tile Support
```
#$ CUSTOM_TILE_FILE_PATH = <TILE URL>
// Access-Control-Allow-Origin * needed
#$ CUSTOM_TILE_DATA = {"tileWidth": <tileWidth>, "tileHeight": <tileHeight>, "tileName": "User Tile Name", imageWidth: <tileImageWidth>, imageHeight: <tileImageHeight>}
```

## Mobile Button Support

Button lines are supported from 1 to 10.

It is drawn from the top of the button line with a large number.

#name|NAME => Display: NAME, Function: Send key ['#', 'n', 'a', 'm', 'e']

Below is an example.
```
#$ MOBILE_BUTTON_LINE10=%KEY%|Key %KEY_ENTER%|KEt [13]|Etr [27]|ESC [32]|SPA [8]|BSP O @ %ROOM_CHAT%|RChat %PUBLIC_CHAT%|PChat %CLEAR_CHAT%|ClrChat Sy|Save #quit[13]|qui #conduct[13]|cdt
#$ MOBILE_BUTTON_LINE9=# #force[13]|foc #untrap[13]|utr #loot[13]|lot #kick[13]|kic #jump[13]|jmp #sit[13]|sit #invoke[13]|ivk #rub[13]|rub #wipe[13]|wip #pray[13]|pry #offer[13]|ofr #monster[13]|mon #ride[13]|rid #turn[13]|tun #adjust[13]*|adj #name[13]*|nam #dip[13]*|dip #enhance[13]|enh #twoweaphon[13]|twp
#$ MOBILE_BUTTON_LINE8=7|↖️ 8|↑ 9|↗️ w W T R x A P d D E
#$ MOBILE_BUTTON_LINE7=4|← .|. 6|→ c o e a r q z Z f Q t ; :
#$ MOBILE_BUTTON_LINE6=1|↙️ 2|↓ 3|↘️ i , C p _ n20s [16]|msg [24]|att [1]|rep
```

### Special button syntax

`\\\r`: Enter

`\\\ `: Space character in button name, `#force[13]:THIS\\\ IS\\\ FORCE\\\ BUTTON` => THIS IS FORCE BUTTON

`[KeyCode]`: Send the key corresponding to the keycode

`[27]`: ESC, `[32]`: Space, `[13]`: Enter, `[16]`: Message history, `[24]`: Character stats, `[8]`: Backspace, `[1]`: Repeat key

`%ROOM_CHAT%`: Toggle room chat input

`%PUBLIC_CHAT%`: Toggle public chat input

`%CLEAR_CHAT%`: Clear chat history

`%KEY%`: Toggle key input

`%KEY_ENTER%`: %KEY% + Enter

## Font Change (Experimental)
```
#$ EXPERIMENTAL_FONT_PATCH = true
```
Change the font with [Nanum Gothic Coding](https://fonts.google.com/specimen/Nanum+Gothic+Coding?preview.text_type=custom).

# Pin Terminal
```
#$ PIN_TERMINAL = true
```
<img src="https://user-images.githubusercontent.com/58779799/111535193-3350f380-87ac-11eb-8438-06f520f76116.png" width=500>

Always pin the terminal window on top.

## Force Terminal Key
```
#$ FORCE_TERMINAL_KEY = true
```
Ignores the remapping of the webtiles menu key.

## Experimental Arrow Key Support
```
#$ EXPERIMENTAL_ARROW_KEY_SUPPORT = hjklyubn
```
```
#$ EXPERIMENTAL_ARROW_KEY_SUPPORT = number_pad
```
Map the arrow keys to hjkl or 2468. This feature is experimental.