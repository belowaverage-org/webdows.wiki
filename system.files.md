### Details

The **system.files** _object_ is loaded at startup from the [wfs.json](../blob/master/webdows/config/wfs.json) file.

This object contains the file structure of the entire repository.<br>
This object does not contain file contents. Only names of files and directories.

The [wfs.json](../blob/master/webdows/config/wfs.json) file must be re-generated after any file scheme change.
To regenerate [wfs.json](../blob/master/webdows/config/wfs.json), Please use a script similar to [wfs.php](../blob/master/WFS.php)

### Example

```javascript
var explorerFolder = system.files.webdows.resources.explorer;

console.log(explorerFolder);


//Console Output

Object {
    0: "1.ogg",               //File
    1: "1.png",               //File
    2: "1.woff",              //File
    3: "10.png",              //File
    4: "2.png",               //File
    5: "4.png",               //File
    6: "6.png",               //File
    7: "7.png",               //File
    8: "8.png",               //File
    9: "9.png",               //File
    10: "animation.js",       //File
    11: "explorer.css",       //File
    basic: Array[2],          //Folder
    belowaverage: Array[4],   //Folder
    classic: Array[8],        //Folder
    webdows: Array[13]        //Folder
}


```
