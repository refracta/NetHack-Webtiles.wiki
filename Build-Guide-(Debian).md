* Tested on WSL Ubuntu 20.04.

### Env Setting
```bash
git clone https://github.com/refracta/NetHack-Webtiles -b develop
cd NetHack-Webtiles
sh dev/env-debian.sh
PORT=8080 npm start
```

### NetHack-Webtiles-Port Build
```
cd NetHack-Webtiles
cd games/sources/nh366
sh build.sh
```
You can speed up the build by modifying the j flag in build.sh.