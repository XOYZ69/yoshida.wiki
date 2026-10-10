<img src="images/logo.png" alt="yoshida" width="320">

# yoshida wiki

yoshida turns a **design** (layers, parameters and expressions in a JSON file) and a table of **card data** into finished card images. One core renders everything, and three front ends use it: a command-line tool, a visual editor that runs in the browser, and a small server.

This wiki documents version 0.4.0 of the tool and version 1 of the file format.

> Disclaimer: If you are searching for the old python version please check out [0.3.1-python](https://github.com/XOYZ69/yoshida/releases/tag/0.3.1-python)

## Start here

| I want to...                         | Read                                                       |
| ------------------------------------ | ---------------------------------------------------------- |
| Try it and render my first card      | [Getting Started](Getting-Started)                         |
| Render from a script or CI           | [Command Line](Command-Line)                               |
| Host the editor for myself or a team | [Server and Docker](Server-and-Docker)                     |
| Learn how a project is laid out      | [Project Layout and Manifest](Project-Layout-and-Manifest) |
| Design a card by hand                | [Designs](Designs), [Params](Params), [Layers](Layers)     |
| Use the visual editor                | [Builder](Builder)                                         |
| Fix an error message                 | [Diagnostics](Diagnostics)                                 |

## The file format

- [Project Layout and Manifest](Project-Layout-and-Manifest)
- [Designs](Designs)
- [Params](Params)
- Layers: [overview](Layers), [rect](Layer-Rect), [ellipse](Layer-Ellipse), [polygon](Layer-Polygon), [text](Layer-Text), [image](Layer-Image), [group](Layer-Group), [divider](Layer-Divider)
- [Repeat](Repeat), [Extends](Extends), [Effects](Effects)
- Expressions: [overview](Expressions), [literals and units](Expressions-Literals-and-Units), [names and references](Expressions-Names-and-References), [operators](Expressions-Operators), [functions](Expressions-Functions), [templates](Expressions-Templates), [list lookup by key](Expressions-List-Lookup), [constants and functions](Expressions-Constants-and-Functions)
- [Card Data](Card-Data) (JSON and CSV)
- [Rendering Model](Rendering-Model)
- [Diagnostics](Diagnostics) and the list of error codes
- [Formatting and Schemas](Formatting-and-Schemas), [Limits and Versioning](Limits-and-Versioning)

## The tools

- [Getting Started](Getting-Started), [Command Line](Command-Line), [Server and Docker](Server-and-Docker)
- The visual editor: [Builder](Builder), [Canvas](Builder-Canvas), [Layers](Builder-Layers), [Inspector](Builder-Inspector), [Params](Builder-Params), [Card data](Builder-Card-Data), [Files](Builder-Files), [Problems](Builder-Problems), [Expression editor](Builder-Expression-Editor), [Shortcuts](Builder-Shortcuts)
- [Saving, Images and Privacy](Saving-Images-and-Privacy)
- [Examples](Examples), [board game example](Example-Board-Game)

## For contributors

- [Building from Source](Building-from-Source)
- [CI and Deployment](CI-and-Deployment)
- [Architecture](Architecture), [WASM Interface](WASM-Interface), [Server API](Server-API)
- [Known Gaps](Known-Gaps)
- [Third-Party Notices](Third-Party-Notices)

![A card rendered from the feature-tour example](images/tour-blue.png)
