## ☁️ Installation

Install [Node JS from the official website](https://nodejs.org/).
Then open the windows console and install it with the following command:

```bash
npm install -g docs_gm
```

To view the HELP of docs_gm run:

```bash
docs_gm --help
```

You can also see the help for some specific command:

```bash
docs_gm generate --help
```

----------

## ❓ How to use it

### > First: Document your project

You will need to document your scripts following JSDoc syntax. You can learn more about in the [official JSDoc website](http://usejsdoc.org/)

For example:  In the script `my_script`

```js
/// my_script(coffee_type, cakes_number [, clean_after_work]);
/**
 * This script will do a lot of things. Like make
 * coffee, and bake a cake. It will return the
 * index of the generated breakfast.
 *
 * @param {string} coffee_type - The type of coffee
 * you want
 * @param {integer} cakes_number - The number of cakes
 * to bake.
 * @param {boolean} [clean_after_work] - Specify if the
 * table must be cleaned after the baking process.
 * The default is true.
 *
 * @returns {Breakfast} The index of the generated
 * breakfast.
 */

if (argument[0] === "latte") {
   // your code here...
   // blah blah blah
   // more code
}
return foo;
```

docs_gm supports both `/// triple slash comments` and `/** JSDoc single line and multiline comments */`

The following JSDoc tags are supported by gm_docs:

- [`@description`, `@desc`, and inline description (like the above example)](https://jsdoc.app/tags-description.html)
- [`@param`, `@arg`, `@argument`](https://jsdoc.app/tags-param.html)
- [`@returns`, `@return`](https://jsdoc.app/tags-returns.html)
- [`@private`](https://jsdoc.app/tags-private.html)
- [`@function`, `@func`, `@method`](https://jsdoc.app/tags-function.html)
- [`@example`](https://jsdoc.app/tags-example.html)
- [`{@link}`, `{@linkcode}`, `{@linkplain}`](https://jsdoc.app/tags-inline-link.html)
- More tags will be supported in the next updates

### > Second: Run gm_docs from the command line

Navigate to the directory you have your GameMaker project. For example, for GameMaker:

```bash
cd C:\Users\YOUR_USER\Documents\GameMaker\Projects\my-project-name
```

or for GameMaker:Studio 2 (windows)

```bash
cd C:\Users\YOUR_USER\Documents\GameMakerStudio2\my-project-name
```

To GENERATE the documentation for the current project run:

```bash
docs_gm generate
```

If you want to change the default (Ugly) configuration run the following command and follow the instructions on the screen to add the configuration file to your project.

```bash
docs_gm init
```

You must follow the instructions that appears on the console and then you can edit the configuration file with any text editor and re-run `docs_gm generate`.

You can also override some specific configuration using the arguments on the console: 

```bash
docs_gm generate [folder]

Generates the documentation HTML files for the specified project path

Options:
  --version       Shows version number                                [boolean]
  --help          Shows help                                          [boolean]
  --template      The template name to use                             [string]
  --outputFolder  The output folder of the documentation               [string]
  --pattern, -p   The glob pattern to use to include files in the project
                  documentation                                        [string]
  --root          The project root GameMaker folder. For example, if you want to
                  document your inventory system, you can use
                  "scripts/inventory_system/"                          [string]
  --noOpen        The documentation will not be opened on the browser after the
                  generation                         [boolean] [default: false]
  --scriptPages   If true, it will generated one page for each script in the
                  project.                            [boolean] [default: true]
  --folderPages   If true, it will generated one page for each folder in the
                  project.                            [boolean] [default: true]
```

# Inline links

To add an inline link inside the documentation simply use the [`{@link}`](https://jsdoc.app/tags-inline-link.html) JSDoc inline tag. For example:

```js
/// my_second_script();
/**
 * This script is complementary to {@link my_script}. It also makes coffee. 
 * For more information, check {@link https://yourwebsite.com/tutorial|This amazing tutorial}
 */
```

Syntax:

```
{@link namepathOrURL}
{@link namepathOrURL|link text}
{@link namepathOrURL link text (after the first space)}
```

You can also use `{@linkcode}` to show the link in a monospaced font. Or `{@linkplain}` as an alias of `{@link}`.