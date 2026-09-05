![Logo](https://github.com/TheBlackSwitch/infill/blob/main/ASSETS/logo_long.png)
Welcome to the documentation!
Here you'll find refrences and examples on how to interact with the library. Let's get started!

# 🖥️ Installation
There are 3 install methods available

## JavaScript

### NPM
```
$npm install infill
```

### ES MODULE
```ts
import * as Infill from 'https://cdn.jsdelivr.net/npm/infill@latest/dist/esm/main.js'
```

### HTML script tag
```html
<script src="https://cdn.jsdelivr.net/npm/infill@latest/dist/script/main.global.js"></script>
```

> [!TIP]
> The ES module and script tag have all dependencies bundeled so you only need a single import!

## CSS
```html
<style src="https://cdn.jsdelivr.net/npm/infill@latest/dist/css/main.css"></style>
```

# ⚡Getting started
- [Basic Implemention](#basic-implementation)
- [Options](#options)
- [Methods](#methods)
- [Changing themes](#changing-themes)
- [Custom themes](#custom-themes)

# 🫂Contributing
Thanks for your interest in collaborating, we love your intent to improve this open source project.

All of our code is written in the ``src`` folder. We use standard typescript as a pre-compiler and would like to keep this library lightweight.

A dev environment is already included under ``demo``. Build the project using ``npm run build`` This will automatically build all distribution formats and copies over the library to your ``demo`` folder. 

This way you can use ``npm run demo`` which will load up a local server on ``http://localhost:8002`` to test out your changes. Open this in your preferred web browser.

> [!WARNING]
> Fully AI generated commits won't be accepted so don't even bother.

# ⭐ Basic implementation

Implementing the editor is really easy. You just make a single object which will handle everything.
```ts
const editor = new Infill.Editor(parent_element: HTMLElement, options?: Infill.options, width?: string, height?: string, placeholder?: string);
```

Let's break down the arguments:
- <ins>parent_element</ins>: Infill will insert the editor inside this element
- <ins>options</ins>: An object containing all options. More on that later <sup>(optional)</sup>
- <ins>width</ins>: The desired width of the editor (specified in a css format EG: ``"100%"``, ``"500px"``, ``"60vw"``) <sup>(optional)</sup>
- <ins>height</ins>: The desired height of the editor (specified in a css format) <sup>(optional)</sup>
- <ins>placeholder</ins>: A small placeholder text which will be displayed when the editor is empty and not focused <sup>(optional)</sup>

# ⚙️Options

You may also specify custom options to override the default options. Here are all available options:
```jsonc
{
    "nav": {
        "header": true,                       // Enable the header buttons
        "bold": true,                         // Enable the button for bold
        "italic": true,                       // Enable the button for italic text
        "strikethrough": true,                // Enable the button for strikethrough
        "highlight": true,                    // Enable the button for highlights
        "underline": true,                    // Enable the button for underline
        "code": true,                         // Enable the button for code
        "code_block": true,                   // Enable the button for code blocks
        "list": true,                         // Enable the button for lists
        "blockquote": true,                   // Enable the button for block quotes
        "link": true,                         // Enable the button for links
        "image": true,                        // Enable the button for images
        "coloured": true,                     // Enable the button for coloured text
        "toggle_markdown_parsing": true,      // Enable the toggle to disable the parsing
        "zoom": true,                         // Enable the zoom slider
        "export": true,                       // Enable the export button
        "import": true                        // Enable the improt button
    },
    "enabled_features": [                     // Determines which markdown features are enabled
        Infill.YAMP.Header,
        Infill.YAMP.AlternateHeader,
        Infill.YAMP.BlockQuote,
        Infill.YAMP.Code,
        Infill.YAMP.CodeBlock,
        Infill.YAMP.Color,
        Infill.YAMP.Emphasis,
        Infill.YAMP.Strikethrough,
        Infill.YAMP.UnderscoreEmphasis,
        Infill.YAMP.Highlight,
        Infill.YAMP.Underlined,
        Infill.YAMP.HorizontalRule,
        Infill.YAMP.Image,
        Infill.YAMP.Link,
        Infill.YAMP.List,
        Infill.YAMP.Table,
        Infill.YAMP.EscapeIncompleteHtml
    ],
    "keyboard_shortcuts_enabled": true        // Determine whether keyboard shortcuts for syntax should be allowed
}
```

# 🔗Methods
Infill also offers some useful methods to simplify interacting with the editor.

## Set cursor
```ts
Editor.set_cursor(pos: number)
```
Set the position of the cursor within the markdown text

**Args**:
 - <ins>pos</ins>: number (the position to move the cursor to)

## Get markdown
```ts
Editor.get_markdown()
```
Get the markdown contents of the editor.

**Returns**:
 - <ins>string</ins>: the markdown contents of the editor

## Get HTML
```ts
Editor.get_html()
```
Get the parsed html contents of the editor.

**Returns**:
 - <ins>string</ins>: the html contents of the editor

## Get button state
```ts
Editor.get_button_state()
```
Get's the state of the enable-toggle and zoom-slider.

**Returns**:
 - <ins>object</ins> {
   - <ins>zoom_slider</ins>: number (A value ranging from 0 - 100 for the amount of zoom)
   - <ins>markdown_enabled</ins>: boolean (Whether the markdown parsing is enabled)
}

## Get cursor pos
```ts
Editor.get_cursor_pos()
```
Get the position of the cursor inside the underlying markdown

## Set button state
```ts
Editor.set_button_state(state: {zoom_slider: number, markdown_enabled: boolean})
```
Set the state of the toggle and zoom slider.

**Args**:
 - <ins>state</ins> {
   - <ins>zoom_slider</ins>: number (A value ranging from 0 - 100 corresponding to the amount of zoom)
   - <ins>markdown_enabled</ins>: boolean (Whether the markdown parsing is enabled)
}

## Set markdown
```ts
Editor.set_markdown(value: string)
```
Set the markdown contents of the editor

**Args**:
 - <ins>value</ins>: the markdown contents of the editor

# 📜License

___
YAMP &copy; 2026 by theblackswitch is licensed under GPL v3.0.

**Additional condition**: The content of this work, as a whole or in parts, may **not** be used for training, fine-tuning, or enhancement of artificial intelligence systems, machine learning models or any other type of program where computers use data and algorithms to learn patterns and make predictions without being explicitly programmed. This includes, not only and all, for commercial, non-commercial, educational, research, or personal projects.
___





