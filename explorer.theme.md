### Details
This method will change the Explorer theme. Resulting in differently styled windows.

This method loads in a CSS file named index.css located in webdows/resources/explorer/**ThemeName**

This method always returns the name of the theme that is currently loaded.

### Arguments

explorer.theme(_string_ **ThemeName**);

**ThemeName** _optional_: Name of the folder containing the theme in webdows/resources/explorer/**ThemeName**

### Example
```javascript
var currentTheme = explorer.theme('classic');

//currentTheme would equal "classic"
```
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/explorer.theme1.png)
![](https://raw.githubusercontent.com/krisdb2009/webdows-docs/master/images/explorer.theme2.png)