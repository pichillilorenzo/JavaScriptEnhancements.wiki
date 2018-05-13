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
  * [Field](#extract-field) (current method, field declaration, class constructor)
  * [Parameter](#extract-parameter)
  * [Method](#extract-method) (global scope, current scope, class method)

Some of these features, such as [Safe Move](#safe-move), will work only on JavaScript projects (see [Creating a JavaScript Project](https://github.com/pichillilorenzo/JavaScriptEnhancements/wiki/Creating-a-JavaScript-Project) page).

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

If you choose an existing path, then you will be asked for a confirm to append the exported function to the chosen file. Instead, if you choose a new path, then the exported function will be the **default export**.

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

If you choose an existing path, then you will be asked for a confirm to append the exported class to the chosen file. Instead, if you choose a new path, then the exported class will be the **default export**.

See [Export Function](#export-function) for screenshots.

### Export Variable

Put your cursor over a variable and then execute the command. You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the destination path of the new file and also see the preview. 

If you choose an existing path, then you will be asked for a confirm to append the exported variable to the chosen file.

See [Export Function](#export-function) for screenshots.

## Safe Copy
[Context Menu, Main Menu, Side Bar Menu] [Preview Available]

It will copy the current opened JavaScript file in a new file respecting the dependencies imported into it. If the new destination file is an existing file, then you will be asked to confirm the overwrite.

**NOTE**: If you want this command checks all the imported/exported JavaScript dependencies and not just those with `@flow`, you need to add `all=true` into the `.flowconfig` `[options]`. See [here](https://flow.org/en/docs/config/options/#toc-all-boolean).

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1cv7zONk2wp4Q6R0uTZ54_YNAKyeOBEqP&export=download" />
</p>

Change destination path or use the [Folder Explorer](/pichillilorenzo/JavaScriptEnhancements/wiki/Folder-Explorer) feature to navigate through your folders:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1U1Gz33-90TXgeaSQuzAyegMt_nq7gpkR&export=download" />
</p>

Click on the `PREVIEW` button to see the preview:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1-viOxggpN_GR1MCNk7XrUu55_5-uQZnl&export=download" />
</p>

Click on the `COPY` button and you will get this final result:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1BaJ5sx5-mMrfTG48vMw1YwkPyL7X0huk&export=download" />
</p>

## Safe Move
[Context Menu, Main Menu, Side Bar Menu] [Preview Available]

It will move the current opened JavaScript file in a new file respecting the dependencies imported into it and it will also update the path on the `import` statement of the files that uses it such as a dependency. If the new destination file is an existing file, then you will be asked to confirm the overwrite.

**NOTE**: If you want this command checks all the imported/exported JavaScript dependencies and not just those with `@flow`, you need to add `all=true` into the `.flowconfig` `[options]`. See [here](https://flow.org/en/docs/config/options/#toc-all-boolean).

See [Safe Copy](#safe-copy) for screenshots.

## Safe Delete
[Context Menu, Main Menu, Side Bar Menu] [Preview Available]

It will delete the current opened JavaScript file. Clicking on the `PREVIEW` button, you could see a list of files that uses it such as a dependency (`import`). Before deleting the file, you will be asked to confirm it.

**NOTE**: If you want this command checks all the imported/exported JavaScript dependencies and not just those with `@flow`, you need to add `all=true` into the `.flowconfig` `[options]`. See [here](https://flow.org/en/docs/config/options/#toc-all-boolean).

See [Safe Copy](#safe-copy) for screenshots.

## Extract
[Context Menu, Main Menu]

Creates new function/variable/etc. with original selection as the body. For Variable, Field and Parameter, the selection NEED to be an **Expression Statement**, otherwise it won't work.

### Extract Variable

Creates new variable with original selection on the assignment.

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1Nv1CgB5S0IWxk01iEuwvI3c7rqN3qDji&export=download" />
</p>

You will asked also to choose among `let`, `const` and `var`. Moving the selection of this items will update the current view automatically.
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1vgnCzWAAXgDG9aVcRrVLxI-SMZQAw3aH&export=download" />
</p>

After that, you could change quickly the name of this new variable because of automatic selections:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1-Jj0r0JnVhta1DKsrMZmkbTWol7-2fCk&export=download" />
</p>

### Extract Field

Creates new field with original selection on the assignment.

You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the field name and also in which scope it need to be added: 
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1DtaAbAYiAutEZXzPbxRoUvnFQOzM7q4R&export=download" />
</p>

In this case I'm choosing the `Class constructor` option:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1qbCVIBRWeSGAMKaXBmyWgrWBHhp31r89&export=download" />
</p>

After that, you will see something like this:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1WNspohx3ZGnI9FTYY4C1GAqbY9RYVx8y&export=download" />
</p>

### Extract Parameter

Adds new parameter with original selection on the current function.

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1kGqTY2Q6s4ErIiHBiwd78ccQn8-1rnry&export=download" />
</p>

After that, you could change quickly the name of this new parameter because of automatic selections:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1-foqlpO5vEYKDEHmYdpUPU_Wc85Qrifw&export=download" />
</p>

### Extract Method

Adds new function to global/current scope or adds a new class method to the current class with original selection as the body.

You will see a new view opening to the right (see [WindowView](/pichillilorenzo/JavaScriptEnhancements/wiki/WindowView) feature) where you could type in the function name, parameters and also in which scope it need to be added: 

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=11WvSQMNEI2A-A4ZUAmq4PFx6XD9sehlI&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1ZBUtH1-GmpVwzzV51SAEHUeY_I3ysw11&export=download" />
</p>

In this example I'm choosing the `Global scope`:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1zNlm1YpAWT_f6IBzrmIFlOSHhYj48F5A&export=download" />
</p>

And you will get this:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1l-IYor5sQpQ6tYYWgY4yUntbr63eYio0&export=download" />
</p>

In this other example I'm choosing the `Current scope`:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1jqnyA10l-elBAAKl-ImA_hutjhTAB_tI&export=download" />
</p>

And you will get this:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1WmiJ0eu6hXk4wdeQmOkVHUflwv8W0GuJ&export=download" />
</p>

In this other example I'm choosing the `Class method`:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1UON09wVKHSHqgxma3CbDviArrvv-yfmE&export=download" />
</p>

And you will get this:
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1HS8U4VZVneHkOOFfY3BlbxTXI3-wJTKO&export=download" />
</p>

</div>