# Notice
This next part will assume you have a [PolygonDB](https://github.com/JewishLewish/PolygonDB) server ready
# Step 1: Install npm package
```
npm i ployconjs
```
# Step 2: Connect to PolygonDB
```js
const ploycon = require('ployconjs');

const db = new ploycon("localhost:8000","Better_Password");
```
You will replace "localhost:8000" with your server URL and "Better_Password" with your DB key.