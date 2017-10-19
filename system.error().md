### Details
Notifies user if an error has occurred.
If explorer shell has not loaded, this message will be displayed in a blue screen.
If the explorer shell is loaded, the message will be prompted with a window.

This method allows app developers to deliver a consistent error interface for users.

### Arguments

system.error(_string_ **errorDescription**, _string_ **filePath**);

**errorDescription**: Description and details of the error.<br>
**filePath**: Path of the file that the error originated from.<br>

### Example

```javascript
system.error('Test Error', 'test.js');
```
#### If explorer is loaded:
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/error.png)
#### If explorer is not loaded:
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/error2.png)