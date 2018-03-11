<div align="justify">

Feature list:
* [On Hover Description](#on-hover-description)
* [Show Hint Parameters](#show-hint-parameters)
* [Unused Variables](#unused-variables)
* [Flow Goto Definition](#flow-goto-definition)
* [Bookmarks Project](#bookmarks-project)
* [Sort `import`](#sort-import)
* [Expand Abbreviation](#expand-abbreviation)
* [Evaluate JavaScript](#evaluate-javascript)
* [Can I use?](#can-i-use)
* [JSDoc](#jsdoc)
* [Surround With](#surround-with)
* [Delete Surrounded](#delete-surrounded)
* [Create Class from object literal](#create-class-from-object-literal)
* [Sort array](#sort-array)
* [Split string lines to variable](#split-string-lines-to-variable)

## On Hover Description

Just put the cursor over a name of a function, property, etc. and you will see appear a little popup with all the information about it and, also, a link the the definition of it:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1C750K31RCZhshE8uH-igQF6-shwuRKyF&export=download" />
</p>

## Show Hint Parameters

If you want know the parameters of a function, just use the default key binding `super` + `alt` + `s`:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1PsWpV4XfGpNgUuKl0N8Ap8r4xLlZ_J1K&export=download" />
</p>

You could also use the Context Menu and click on `Show Hint Parameters` or you could find it under `Tools > JavaScript Enhancements > Show Hint Parameters`.

## Unused Variables

With this feature you could see your unused variables/functions/classes inside your file. They will be highlighted with a yellow underline and a dot in the gutter:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1fU49U0nyFcjwb6wVcsuCC-oJ7e3EC-BJ&export=download" />
</p>
<!-- start screenshot code -->
<!--
// @flow

let unusedVariable = 42

function unusedFunction () {
  return false
}

let myVariable = true
console.log(myVariable)
-->
<!-- end screenshot code -->

You can navigate unused variables/functions/classes opening the Sublime Text Command Palette and typing `Unused Variable:`:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1iaEQlEyU0rlLac5dtZ8p_GAzqiOBmZnz&export=download" />
</p>

## Flow Goto Definition

If you want to go where the definition of a certain function, class, etc. is, just go with the cursor on it and use the Context menu option `Flow Goto Definition` or use the popup of [On Hover Description](#on-hover-description) feature and click on `Go to defintion`. You could find it also under `Tools > JavaScript Enhancements > Flow Goto Definition`.

## Bookmarks Project

They differs from normal bookmark of Sublime Text. In fact you could set and save your bookmarks per project, in order also to search a bookmark in the whole project or only in the current view:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1QBC3hW-aUtv_bikKyt2-KhGbQ2tr9jTb&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1izp_ZVG6n34GIcE0gQpB_Atj-PHKU4IV&export=download" />
</p>

Using Command Palette:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1NpewSINixcrygL0GgqaGiJ1a9K7uILll&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1THG9F2V7XmdjFcfvbNzeaZayWGiw-brL&export=download" />
</p>

## Sort `import`

With this feature you could sort alphabetically all of your `import` inside a file:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=14ibzTqKulxC7dH5JaAbhV_wZm4Sm1lif&export=download" />
</p>
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1l4tp3q14JRKim9vq4mputNWkuQpgs7Ov&export=download" />
</p>
<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1E-MU_FebX0CWO5QbgMhoLIRJJCviSagI&export=download" />
</p>

## Expand Abbreviation

This feature is similar (but much simpler) to the Emmet plugin - "Expand Abbreviation" feature. If you want repeat n-times a line of code, select the code with something like `*5` (repeat 5 times) at the end of the selection and then you will have this:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1NlDqecOyNO4XEkEZELLSOWwLJ1x6C4KC&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1zKHNbDx9qsRvHwDv7QqqWnT5XDAjIcWk&export=download" />
</p>

## Evaluate JavaScript

With this feature, you could evaluate your javascript code inline using `--print` flag of node.js command. After the code execution, you will see the result and the `Execution Time`. Select the rows that you want to evaluate and then:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1wH9GOZDTTlNv5y5LJ3Kh_syBMCsSNlAY&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1DxnxpN-X0F9ZNoFVF_NiM_a1_x1fHSp-&export=download" />
</p>

You could use also this feature directly on the current line with the corresponding menu option.

**Note**: `undefined` at the end is coming from `node --print`, so don't worry about that!

## Can I use?

This feature uses "can i use" json data from [caniuse](https://github.com/Fyrd/caniuse) repo, that contains raw data from the [caniuse.com](http://caniuse.com) support tables.

You can use this feature in HTML, CSS and JavaScript context!

Just put the cursor on the word you want to check, then open the Context Menu and click on "Can I use?" option. It will appear an input panel with all items that have a name matching with the word:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1jUtBph_MR_jB4P2aVg7g1MCZQB_n9oBQ&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1S1ZGaFAkT4X2ylri1I0kB9UOyOPGMC04&export=download" />
</p>

You could use also the default key binding: `super` + `alt` + `w`.

After selecting an item from the list, it will appear a popup with all information about it:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1gT4IDMJ-D9-cfzPe9ytq1davrU8oZbyT&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1EsUVySjYsO5zmD-CdEtZrMSDb-lUd57c&export=download" />
</p>

Furthermore you could find the complete list under `Tools > JavaScript Enhancements > Search on "Can I use" list`:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1mJSzq5kkpwDnjKkKZSl2mTSwCLZFafIL&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1nfonvT0r_yv1fbDtn4Q5JSWoj1l_fgxy&export=download" />
</p>

## JSDoc

This feature uses https://github.com/jsdoc3/jsdoc to generate API documentation. You could find it under `Tools > JavaScript Enhancements > JSDoc`. There are 2 options:

* Generate Documentation: uses the jsdoc command line to generate documentation.
* Add a jsdoc configuration file: it will add a conf.json file with default values to the current project folder.

This feature could be used only inside a project.

To define the path of your custom configuration file, you could do it in the `project_settings.json` (inside the `.je-project-settings` folder) and then change the value for:
```json
  "jsdoc": {
    "conf_file": ""
  }
```
The path could be absolute or relative to the path project (without considering the `.je-project-settings` folder!!!).

How to use JSDoc: [usejsdoc.org](http://usejsdoc.org/)

## Surround With

This is a feature that you could find in the Context Menu. To enable this option, you must select the text you want surround. You can surround code with:

* if statement
* if else statement (this works only if you select 2 regions)
* while statement
* do while statement
* for statement
* try catch statement
* try finally statement
* try catch finally statement
* function
* anonymous function
* arrow function
* async function
* iife function
* generator function
* block {}

These options work also on multiple selections at once.

## Delete Surrounded

This is a feature that you could find in the Context Menu. Options are:

* Strip quoted string

These options work also on multiple selections at once.

## Create Class from object literal

This is a feature that you could find in the Context Menu. This option create a JavaScript Class from an object literal (Constructor with all setter and getter for each field). You could set default values or use the string `"required"` to say that a field hasn't a default value.

To work properly, you must declare a variable and assign an object literal to it, like this example:

```javascript
var Person = {
  name: "required",
  surname: "required",
  email: "",
  age: 18
}
```

Then put the cursor inside the object literal and then open the Context Menu. Clicking on `Create Class from object literal` it will produce:

```javascript
class Person {

  constructor (surname, email="", age=18, name) {
    this.surname = surname;
    this.email = email;
    this.age = age;
    this.name = name;
  }

  get surname() {
    return this.surname;
  }

  set surname(surname) {
    this.surname = surname;
  }

  get email() {
    return this.email;
  }

  set email(email) {
    this.email = email;
  }

  get age() {
    return this.age;
  }

  set age(age) {
    this.age = age;
  }

  get name() {
    return this.name;
  }

  set name(name) {
    this.name = name;
  }

}
```

## Sort array

This is a feature that you could find in the Context Menu. Just put the cursor between brackets and it will appear a menu with these options:

* Sort array ASC ( compare function: function(x,y){return x-y;} )
* Sort array DESC ( compare function: function(x,y){return y-x;} )
* Sort array alphabetically ASC
* Sort array alphabetically DESC

These options work also on multiple selections at once. Example:

```javascript
let foo = [1,50,3,76,9,0]
```

After clicking on `Sort array ASC` you will see:

```javascript
let foo = [ 0, 1, 3, 9, 50, 76 ]
```

## Split string lines to variable

This is a feature that you could find in the Context Menu. Just put the cursor between a string with multiple lines and this option will appear in the context menu. It will split the string and, for each line, it will be concatenated to a variable named `str`.

This option works also on multiple selections at once. Example:

```javascript
`This is
a string with
multiple lines
`
```

After clicking on `Split string lines to variable` you will see:

```javascript
let str = ""
str += 'This is'
str += 'a string with'
str += 'multiple lines'
```

</div>