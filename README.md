"homepage": "https://<username>.github.io/<repository-name>"
npm install gh-pages --save-dev
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
npm run deploy
