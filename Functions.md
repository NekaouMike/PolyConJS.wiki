# Open
Checks for the DB to be open. Recommended to use it so that you don't preemptively send requests to the server.<br/>
```js
console.log(await db.open);
```
***
# Close
Closes the DB connection
```js
db.close()
```
***
# Record
Records data into the database. this has 4 parameters <br/>
* Table <string>
*  _Row_ <int>
*  Location <string>
*  Data <string>
```js
console.log(await db.record("ExampleDB",0,"name","Data").catch(err => console.log(err)))
```
***