### Details
This method will load place a \<script> tag with the selected path in the document header momentarily to allow the browser to load in the required script. This method does not provide a callback since it is synchronous.

Only use this method if **system.loader()** causes compatibility issues.

### Arguments

system.force_load(_string_ **Path**);

**Path**: Path of the script to be executed.

### Example
```javascript
/* /folder/script.js Contents
console.log('I have been loaded, and executed.)
*/


var path = '/folder/script.js';

system.force_load(path);


/* Console Log
I have been loaded and executed.
*/
```