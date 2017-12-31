<div align="justify">

For example I have an Express project, but i don't have the Flow definitions about `express` self, so I get these errors:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1YeUzUlwe0c5YB-7bYBYKRn1jCch9E20u&export=download" />
</p>

So, to add a new definition with flow-type into your JavaScript project go to `Tools > Flow > Add Flow definition`:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1fp1Nz1pC6TBAQ5ZRIEOG5w1UY0J7fsC7&export=download" />
</p>

Then search for `express` with search-bar at the bottom of Sublime Text:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=18v9KNUXx9Vgqr1eslL6dNS4WJT47jV92&export=download" />
</p>

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1DW5LDlX58iXIWPit2xYvjKRAPLq-7Ltf&export=download" />
</p>

At the end of the search done with the `flow-typed` CLI (**flow-typed is a central repository for Flow library definitions**, more info [here](https://github.com/flowtype/flow-typed)), if it didn't find anything then Sublime Text will inform you with this message `No definitions found, sorry!` at the bottom of the view, instead if it gets some results then you will see this:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1nQhi23KUVw_qk4FhA9_iVSka4Y9XkgS6&export=download" />
</p>

In this case I select the second option, then it will start with the installation process with this message at the bottom of the view `Installing definition package_name@version...`. If the installation isn't successful then you will see `Can't install package_name@version definition! Something went wrong, sorry!` message, instead if it is successful you will see this message at the bottom of the view:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1spTSx4EhePbPHc29M9wkBpqSx1_nHL0X&export=download" />
</p>

The new definition is installed in the standard directory of `flow-typed` CLI, so in your project you will see a new folder named `flow-typed`. After that, you won't get the errors previously seen anymore:

<p align="center">
  <img src="https://drive.google.com/uc?authuser=0&id=1N9x5z0KdUDWAIS01KvMa9CAS8b0QIO-h&export=download" />
</p>

</div>