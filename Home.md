Welcome to the kinectron wiki!


To Setup Kinectron 

Make sure Node and NPM are installed
check by using node -v and npm -v in command line
if the command returns the version number (something like 4.4.5) you’re good to go

Install electron 
npm install -g electron-prebuilt 

Install Kinect2
npm install kinect2

Install node-gyp and its dependencies
npm install -g node-gyp
install dependencies for your system based on this link https://github.com/nodejs/node-gyp

Build kinect2 for electron usage — https://github.com/wouterverweirder/kinect2#electron
node tools\electronbuild.js --target=0.30.2 --arch=x64
**target should be the electron version you have installed. used electron -v to find your version. 