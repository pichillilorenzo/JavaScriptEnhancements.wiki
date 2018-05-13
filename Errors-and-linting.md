<div align="justify">

First of all you need to create a JavaScript project (see [Creating a JavaScript Project](https://github.com/pichillilorenzo/JavaScriptEnhancements/wiki/Creating-a-JavaScript-Project) page). Also, see below to know how to enable it in non-project files.

Type checking is done by Flow. To permit Flow to type check your files in the project, you must add the `// @flow` comment (see how it works: [Flow - Docs](https://flow.org/en/docs/) and [.flowconfig](https://flow.org/en/docs/config/)). To see what is the error, go with the cursor over the text. It will appear a red box with the error, like this:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1r8IDItL03tPFwCCsTIdW54rRpascnHAF&export=download" />
</p>
<!-- start screenshot code -->
<!-- 
// @flow

function myFunc(arg1: number, arg2: string): boolean {
  return arg1.toString() == arg2
}

myFunc(true, "12")
-->
<!-- end screenshot code -->

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1hjtcvuMNZe7NP3_nE10X_6qEEbLvl-AA&export=download" />
</p>
<!-- start screenshot code -->
<!-- 
// @flow

let number = 42;
number.test_function
number.another_test_function
-->
<!-- end screenshot code -->

You could also copy to clipboard the error.

Errors will be shown also at the bottom of the editor:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1L0vvGKe1n_4AkEahY6kAgPzChLYurV5K&export=download" />
</p>

Also, you will get errors about wrong `.flowconfig` file configuration:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1fCmWkj5r6tPlmyJQ4LKJD6VgVi1iJYOB&export=download" />
</p>

If you want disable Flow type checking completely on your project, just go to the `project_settings.json` and set `"flow_checker_enabled": false`.

To be able to apply the Flow type checking also in a file that is not an element of a project, you could activate the option in `Tools > JavaScript Enhancements > Use Flow checker on current view (Not used in project)`:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1vu4zTSUnasP1FRCDW2YZCHhEzgkvJlvQ&export=download" />
</p>

You can navigate errors in a project using:

Shortcut | Description
--- | ---
`super` + `alt` + `b` | Go to next JavaScript error
`super` + `alt` + `v` | Go to previous JavaScript error

or opening the Sublime Text Command Palette and typing `Flow: `:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1qyNwc6AsnJY8NR0glaPj2Z1L-RIsbFRb&export=download" />
</p>

</div>