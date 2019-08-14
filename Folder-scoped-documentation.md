## Folder scoped documentation

If you want to add documentation for one folder containing multiple scripts, you can create a GameMaker script called: `FOLDER_anyname` or `MODULE_anyname` inside your folder and add a simple JSDoc comment inside that script with the documentation for your module. You can use [markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). 

For example:

```text
+ scripts [root folder]
  + inventory_system [folder]
    - FOLDER_inventory_system [script]
    - inventory_add_item [script]
    - inventory_get_item [script]
    - inventory_draw [script]
```

Inside `FOLDER_inventory_system` script you can write something like this:

```js
/**
 * Inventory System
 * ================
 *
 * > By Javier "Ciberman" Mora
 *
 * You can use this functions to create your inventory
 * and you need to... bla bla bla...
 * More documentation **with markup** here.
 *
 * - You can create bullets
 * - with items
 *
 * And also add [links](http://google.com).
 */
```

Note that you need to activate the option `"folderPages"` inside your `docs_gm.json` or pass the argument as a command line option. For example: `docs_gm generate . --folderPages=true`

> Note: you can create multiple subfolders and document each one with one `MODULE_` or `FOLDER_` script inside each subfolder.