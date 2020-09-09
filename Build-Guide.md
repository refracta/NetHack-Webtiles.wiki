```
git clone https://github.com/refracta/NetHack-Webtiles
cd NetHack-Webtiles
chmod -R 777 ./dev

./dev/build-docker.sh
./dev/install-node-dependency.sh
./dev/init-nginx.sh
service nginx start

npm install

cd ./sources/nh366/
chmod 777 build.sh
./build.sh

cd ../../
npm start
```