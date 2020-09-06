```
git clone https://github.com/refracta/NetHack-Webtiles
cd NetHack-Webtiles
./dev/build-docker.sh

./dev/init-nginx.sh
service nginx start
npm install

cd ./sources/nh366/
./build.sh

cd ../../
npm start
```