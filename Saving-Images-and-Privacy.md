# Saving, Images and Privacy

## Saved in the browser

Every change is saved automatically in the browser's storage (IndexedDB), with **all files of the project**: designs, card data, images and fonts.

- Closing the tab loses nothing. The last project opens again on the next visit, and the **project menu** lists every saved project.
- An example is only saved once you change it, and opening an example from the menu always gives a fresh copy.
- The editor asks the browser to keep this storage (`navigator.storage.persist()`), but **clearing site data still deletes it**. Export a zip to keep a copy.

![The project menu](images/v03-project-menu.png)

## The project menu

The project's name in the top bar opens the menu: new project, open a folder, open a project zip, export the project as a zip, rename, delete from this browser, the projects saved in this browser, and the examples. Next to it the editor shows whether the project is saved in this browser.

## Open a folder, save to a folder

- **Open a folder**: read and write in Chromium-based browsers (Chrome, Edge), read-only elsewhere.
- **Save to folder…** (Chromium): write the whole project to a folder you pick and keep saving there. The result is a normal project folder you can render with the [command line](Command-Line) or commit to git.

## Export and open a zip

**Export zip** downloads the whole project as `<name>.zip` with one folder inside, files at their project paths (images and fonts as files, not base64). The zip opens again with *Open project zip…* (or by dropping it on the window); unpacked, it is a normal project folder for the CLI and the server.

## Images

Images are added with:

- **Upload image** in the top bar,
- *Choose or upload an image* in an image layer, an image param's default or a card's image field,
- **Add files**,
- or by dropping files on the window.

They are copied into the project as `assets/images/<name>` (or the folder chosen in the [Files tab](Builder-Files)) and referenced by that **project path**, never by a path on your computer. URLs (`https://…`) work too; the browser downloads them from that site, which must allow it with CORS headers. See [Layer: image](Layer-Image).

## PNG files

Every PNG that yoshida writes (command line, editor, server) contains only the image: no text chunks, no project, card or user data, no timestamp and no color profile. There is also no resolution (dpi) entry, so programs that print it pick their own scale; print at the size you planned for (for example 100 % for the [board game](Example-Board-Game)). Output is 8-bit RGBA, or 16-bit with `--16bit`. There is no PDF output.

## Privacy

- **Nothing is sent to a server.** Rendering runs in the browser (WebAssembly), and projects live in the browser's storage.
- The only upload is the optional *on server* zip export. It appears only when the editor is served by `yoshida-server` with rendering enabled, and only when you tick it. See [Server and Docker](Server-and-Docker).
- Images given as `https://` URLs are downloaded by your browser directly from the site that hosts them.
- The hosted editor on GitHub Pages is a static site: it has no backend that could receive your data. See [CI and Deployment](CI-and-Deployment).

## Fonts and licenses

Fonts you add stay in your project. Make sure you may use and redistribute them before you share a project or a zip. The examples contain some fonts that are private-use only; see [Third-Party Notices](Third-Party-Notices).
