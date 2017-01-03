If you are getting errors trying to install dependencies (`npm install`), building (`npm run watch`), or missing dependencies, your computer might not have the correct versions of node/npm. If you are using a Mac, try these steps:

1. `brew update` - update brew packages
2. `brew upgrade node` - most likely you have node/npm installed via brew, so update node accordingly.
3. If you have `node_modules` folder in the directory you have having issues with, delete it to start fresh.
4. Run `npm install`
5. Run `npm run build`
6. Run `npm run watch`

If you are on Linux, then update Node/NPM manually: https://docs.npmjs.com/getting-started/installing-node

Check versions of node/npm:  
`node -v`  
`npm -v`

Node v5.x+ and NPM v3.x+ should be supported.