<div align="justify">

You could find refactor commands on the Main Menu under `Tools > JavaScript Refactor`, on the Context Menu and also on the Side Bar Menu. The last one will have only a subset of them.

Refactor Commands are:
* [Convert to arrow function](#convert-to-arrow-function)
* [Export](#export):
  * [Function](#export-function)
  * [Class](#export-class)
  * [Variable](#export-variable)
* [Safe Copy](#safe-copy)
* [Safe Move](#safe-move)
* [Safe Delete](#safe-delete)
* [Extract](#extract):
  * [Variable](#extract-variable)
  * [Field](#extract-field)
  * [Parameter](#extract-parameter)
  * [Method](#extract-method) (global scope, current scope, class method)

## Convert to arrow function
[Context Menu, Main Menu]

Converts a function expression to an arrow function. Put your cursor inside a function expression and then execute the command.

From:
```javascript
setInterval(function () {

}, 1000)
```
To:
```javascript
setInterval(() => {

}, 1000)
```

## Export
[Context Menu, Main Menu] [Preview Available]

Exports a function, class or variable to another file and then import it in the current one.

### Export Function

Put your cursor inside a function expression and then execute the command. You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the destination path of the new file and also see the preview. 

If you choose an existing path, then you will be prompt for a confirm to append the exported function to the chosen file. Instead, if you choose a new path, then the exported function will be the **default export**.

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1uBi3JY5c_5cwGY7fitzvN6pNA2cj7dMS&export=download" />
</p>

Change destination path:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1gTUyvDh7obtM3_cZdJDeTl9vuy9-WxNo&export=download" />
</p>

Click on the `PREVIEW` button to see the preview:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1deT6TInN2epVFl4kiHOYMs6zoAMRbsTb&export=download" />
</p>

You could also use the [Folder Explorer](/pichillilorenzo/JavaScriptEnhancements/wiki/Folder-Explorer) feature to navigate through your folders:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=17kV445gOAesS_ZaLsQfaSqCExdAEhQh0&export=download" />
</p>

Click on the `EXPORT` button and you will get this final result:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1fu2FI9t1AfO7gTplaQ7dBuVtngSa8-oK&export=download" />
</p>

### Export Class

Put your cursor inside a class and then execute the command. You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the destination path of the new file and also see the preview. 

If you choose an existing path, then you will be prompt for a confirm to append the exported class to the chosen file. Instead, if you choose a new path, then the exported class will be the **default export**.

See [Export Function](#export-function) for screenshots.

### Export Variable

Put your cursor over a variable and then execute the command. You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the destination path of the new file and also see the preview. 

If you choose an existing path, then you will be prompt for a confirm to append the exported variable to the chosen file.

See [Export Function](#export-function) for screenshots.

</div>