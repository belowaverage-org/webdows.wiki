#This method no longer exists commits after [[c6529ac|https://github.com/belowaverage-org/webdows/commit/c6529ac09dab08df421270dd9f1191c024597953]]
### Details
This method will place a \<script> tag with the selected path in the document header momentarily to allow the browser to load in the required script. This method does not provide a callback since it is synchronous.

Only use this method if **system.loader()** causes compatibility issues.

_Synchronous XMLHttpRequest on the main thread is deprecated because of its detrimental effects to the end user's experience._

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