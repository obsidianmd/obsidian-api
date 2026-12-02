# Changelog

This CHANGELOG explains breaking changes to the API, and additions that need some context. It is not a full list of changes: each version has only the changes that matter most to plugin developers, and a version with nothing to explain is left out. The versions are those of the Obsidian app. There may be no package version for a version listed below. Each heading links to the release notes of that version. You need a [Catalyst license](https://obsidian.md/help/catalyst) to install an early access version of the app, but not to use its API types.

## [v1.16.0](https://obsidian.md/changelog/2026-12-02-desktop-v1.16.0/)

_Early access: 2026-12-02_

- `instanceof` now works across windows for node and event classes, such as `HTMLElement` and `MouseEvent`. `Node#instanceOf` and `UIEvent#instanceOf` are deprecated. Keep using them until your plugin requires 1.16.0. Other classes, such as `File` and `DOMRect`, still do not match across windows.
- The "More options" menu changed. A `file-menu` listener for the `more-options` source now gets the "File" submenu, so your items appear there. `onHide` runs only if the user opened that submenu.
- Use the new `Plugin#registerPropertyType` to give a property a type while your plugin is loaded. Nothing is saved to the vault. It replaces the private `MetadataTypeManager.setType`, which writes to the user's `types.json` and now logs a deprecation warning.
- New `FileManager#createNewNote` creates a note in the default folder, from the user's default template. `Workspace#openLinkText` uses it when the linked note does not exist yet, so such a note is no longer always empty.
- New `property-menu` event on `Workspace`, to add items to the menu of a property in a note or in a base.
- Files, Search and Tags are now `ItemView`s, so their lists sit inside `.view-content`. Check any selector that expects the list to be a direct child of the view.

## [v1.15.1](https://obsidian.md/changelog/2026-11-12-desktop-v1.15.1/)

_Early access: 2026-11-03. Public: 2026-11-12_

- `setTimeout` and `setInterval` now run on time in minimized and hidden windows. Use `window.setTimeout`, not `activeWindow.setTimeout`: a timer set on a pop-out window never fires once that window closes.
- `FileManager#trashFile` and `FileManager#promptForDeletion` now resolve to `false` when the file could not be moved to the system trash. Check the result before you clean up after a deleted file.
- `Array#contains` and `String#contains` are deprecated. Use the standard `includes`.

## [v1.15.0](https://obsidian.md/changelog/2026-11-02-desktop-v1.15.0/)

_Early access: 2026-10-22. Public: 2026-11-02_

- Obsidian no longer includes Mermaid. Diagrams are drawn with [Pele](https://pele.run/). `loadMermaid()` still works, but it returns a smaller Mermaid-like API: `initialize`, `render`, `parse`, and `getConfig`, `setConfig` and `render` on `mermaidAPI`. The SVG has Pele's classes, so code that looks for Mermaid's classes has to change.
- The `PIXI` global is now loaded when a graph first opens, not at startup. Call the new `loadPixi()` before you use it.
- `prepareFuzzySearch` and `prepareSimpleSearch` now ignore accents on Latin and Greek letters, so `cafe` matches `café`.
- If your editor extension compares full syntax tree node names, it will miss closing tokens, whose names now include `formatting-*-end`. Match a part of the name, such as `formatting-code`, instead.

## [v1.14.4](https://obsidian.md/changelog/2026-10-05-desktop-v1.14.4/)

_Early access: 2026-10-01. Public: 2026-10-05_

- New `TExternalFile`, for a file outside the vault. It extends `TFile`, so an `instanceof TFile` check passes for it too. If your plugin assumes that every `TFile` is in the vault, check for `TExternalFile`. `getRealPath()` gives its path on disk.
- `Side` now accepts `'primary'` and `'secondary'`, which follow the reading direction. `'left'` and `'right'` still work, but they are legacy aliases: in a right-to-left interface, `'left'` means the sidebar on the right.

## [v1.14.1](https://obsidian.md/changelog/2026-09-08-desktop-v1.14.1/)

_Early access: 2026-09-08. Public: 2026-10-05 (v1.14.4)_

- Math is now rendered with MathJax 4 instead of MathJax 3. (1.14.0 used Temml for a short time.) Check any code or CSS that depends on the HTML of rendered math.

## [v1.14.0](https://obsidian.md/changelog/2026-09-02-desktop-v1.14.0/)

_Early access: 2026-09-02. Public: 2026-10-05 (v1.14.4)_

- Setting definitions have an optional `id`. Set it when two settings share a name, or when a name may change.

## [v1.13.1](https://obsidian.md/changelog/2026-06-09-desktop-v1.13.1/)

_Early access: 2026-06-09. Public: 2026-07-30 (v1.13.4)_

- `CloseableComponent` is gone from the types. `Menu`, `Modal` and `PopoverSuggest` now implement `HistoryHandler`.
- `SettingDefinitionGroup#search` is now an object with a `match` function, and Obsidian filters the items for you. In 1.13.0 it was a callback that received the search component.
- The value of a slider is now always shown next to it, so `SliderComponent#showTooltip` was removed and `setDynamicTooltip` is deprecated. Use `setDisplayFormat` to change how the value looks.

## [v1.13.0](https://obsidian.md/changelog/2026-05-28-desktop-v1.13.0/)

_Early access: 2026-05-28. Public: 2026-07-30 (v1.13.4)_

### Declarative settings

You can now describe your settings as data and let Obsidian render them. Settings described this way can be found by the search in Settings, and they are read and saved for you.

```ts
class MySettingTab extends PluginSettingTab {
    getSettingDefinitions(): SettingDefinitionItem[] {
        return [
            {
                name: 'Show word count',
                desc: 'Show the number of words in the status bar.',
                control: { type: 'toggle', key: 'showWordCount', defaultValue: true }
            }
        ];
    }
}
```

By default, values are read from and written to `this.plugin.settings`, so assign your loaded data to `settings` in `onload`. Override `getControlValue` and `setControlValue` if you keep them somewhere else.

`SettingTab#display` is deprecated. Obsidian does not call it when `getSettingDefinitions` returns any definitions, so keep it only to support versions older than 1.13.0. See the [documentation](https://docs.obsidian.md/Plugins/User+interface/Settings) and the [migration guide](https://docs.obsidian.md/plugins/guides/migrate-declarative-settings).

### Misc

- New `ConfirmationModal`, for asking the user to confirm an action. Its buttons close the modal unless your handler returns a truthy value.
- New `Setting#setErrorMessage` shows a validation message under a setting.
- `ButtonComponent#setWarning` is deprecated. Use `setDestructive`, or `setDestructive().setCta()` for the main button.
- **Breaking for CSS:** `--callout-color` now takes any CSS color, such as `#ff0000` or `rgb(255, 0, 0)`. The old form, `255, 0, 0`, no longer works.

## [v1.12.3](https://obsidian.md/changelog/2026-02-23-desktop-v1.12.3/)

_Early access: 2026-02-23. Public: 2026-02-27 (v1.12.4)_

- New `Vault#appendBinary` and `DataAdapter#appendBinary`, to add to a binary file without reading and rewriting all of it.

## [v1.12.2](https://obsidian.md/changelog/2026-02-18-desktop-v1.12.2/)

_Early access: 2026-02-18. Public: 2026-02-27 (v1.12.4)_

- New `Plugin#registerCliHandler` adds a command to the Obsidian CLI. Use your plugin's ID as the command, and `<plugin-id>:<action>` for more commands. An ID that is already taken throws an error.

```ts
this.registerCliHandler('my-plugin:count', 'Count the notes in a folder', {
    folder: { value: '<path>', description: 'The folder to count in', required: true }
}, (params) => {
    const folder = this.app.vault.getFolderByPath(params.folder ?? '');
    return folder ? String(folder.children.length) : 'Folder not found';
});
```

- `FileManager#promptForDeletion` now resolves to a boolean that says if the file was deleted.

## [v1.12.0](https://obsidian.md/changelog/2026-02-10-desktop-v1.12.0/)

_Early access: 2026-02-10. Public: 2026-02-27 (v1.12.4)_

- **Breaking:** `shouldHide` on an option of a Bases view no longer receives the config. The `options` function receives it instead:

```ts
this.registerBasesView('my-view', {
    name: 'My view',
    icon: 'lucide-list',
    factory: (controller, containerEl) => new MyView(controller, containerEl),
    options: (config) => [
        { type: 'toggle', key: 'showTitle', displayName: 'Show title' },
        { type: 'text', key: 'title', displayName: 'Title', shouldHide: () => !config.get('showTitle') }
    ]
});
```

- The option types were renamed with a `Bases` prefix: `DropdownOption` is now `BasesDropdownOption`, `BaseOption` is `BasesOption`, `GroupOption` is `BasesOptionGroup`, and `ViewOption` is `BasesAllOptions`. Only the type names changed.

## [v1.11.4](https://obsidian.md/changelog/2026-01-12-desktop-v1.11.4/)

_Early access: 2026-01-07. Public: 2026-01-12_

- New `App#secretStorage` and `SecretComponent`, for API keys and other secrets. The user picks a secret by name, so several plugins can share one key, and the key itself stays out of your `data.json`. Since 1.11.5, the secrets are encrypted on disk. See [the guide](https://docs.obsidian.md/plugins/guides/secret-storage).

## [v1.11.0](https://obsidian.md/changelog/2025-12-10-desktop-v1.11.0/)

_Early access: 2025-12-10. Public: 2026-01-12 (v1.11.4)_

- New `SettingGroup` puts settings together under an optional heading, in the same style as the app's own settings.
- New `SettingTab#icon`, the icon of your tab in the settings sidebar.

## [v1.10.2](https://obsidian.md/changelog/2025-10-29-desktop-v1.10.2/)

_Early access: 2025-10-29. Public: 2025-11-11 (v1.10.3)_

- New for Bases views: `BasesView#createFileForView` opens the "new note" menu, and `BasesViewConfig#getEvaluatedFormula` evaluates an option as a formula.

## [v1.10.0](https://obsidian.md/changelog/2025-10-01-desktop-v1.10.0/)

_Early access: 2025-10-01. Public: 2025-11-11 (v1.10.3)_

### Bases API

Plugins can now add their own view types to Bases. Extend `BasesView`, render in `onDataUpdated`, and register the view with `Plugin#registerBasesView`:

```ts
class MyView extends BasesView {
    type = 'my-view';

    constructor(controller: QueryController, private readonly containerEl: HTMLElement) {
        super(controller);
    }

    onDataUpdated(): void {
        this.containerEl.empty();
        for (const entry of this.data.data) {
            this.containerEl.createDiv({ text: entry.file.basename });
        }
    }
}
```

`this.data` is replaced every time the results change, so do not keep a reference to it or to its entries. `registerBasesView` returns `false` if Bases is turned off in the vault. See [the guide](https://docs.obsidian.md/plugins/guides/bases-view).

### Misc

- `FileManager#generateMarkdownLink` no longer adds `!` in front of a link to an attachment. If you want an embed, add it yourself.
- New `open-link` event, fired on the active element by the "Follow link under cursor" command.

## [v1.9.0](https://obsidian.md/changelog/2025-05-21-desktop-v1.9.0/)

_Early access: 2025-05-21. Public: 2025-08-18 (v1.9.10)_

- `ButtonComponent` shows a loading spinner while an async `onClick` runs, so return the promise from your handler.
- `window.open(url, '_external')` opens a URL in the user's default browser, even if Web viewer is on.
- Setting the same object on several keys in `processFrontMatter` no longer writes a YAML alias.

## [v1.8.7](https://obsidian.md/changelog/2025-02-18-desktop-v1.8.7/)

_Public: 2025-02-18_

- New `App#saveLocalStorage` and `App#loadLocalStorage` store values for the current vault only.
- New `getLanguage()` returns the language of the app, such as `en`.
- `Notice#noticeEl` is deprecated. Use `messageEl`, or `containerEl` for the whole notice.
- `Vault#copy` now accepts folders as well as files.

## [v1.7.5](https://obsidian.md/changelog/2024-11-04-desktop-v1.7.5/)

_Public: 2024-11-04_

- Run `app.debugMode(true)` in the developer tools to keep the inline source maps of plugins. Without it, Obsidian strips them.

## [v1.7.4](https://obsidian.md/changelog/2024-10-16-desktop-v1.7.4/)

_Early access: 2024-10-08. Public: 2024-10-16_

- Fixed `requestUrl` failing silently when the URL does not resolve.

## [v1.7.2](https://obsidian.md/changelog/2024-09-19-desktop-v1.7.2/)

_Early access: 2024-09-19. Public: 2024-10-16 (v1.7.4)_

### Workspace changes

- Tabs are now deferred: Obsidian does not create a view until its tab is shown. Because of this, `leaf.view` may not be your view yet, so check it with `instanceof`, or call the new `WorkspaceLeaf#loadIfDeferred` first. `WorkspaceLeaf#isDeferred` tells you the state. See [the guide on deferred views](https://docs.obsidian.md/plugins/guides/defer-views).
- `Workspace#revealLeaf` now returns a promise. Await it before you use the view.
- New `Plugin#onUserEnable` is a place for one-time setup when the user enables your plugin. If your plugin has a custom view, open it here rather than in `Plugin#onload`.
- `Workspace#ensureSideLeaf` is now public. It gets a leaf in the sidebar, or creates one if there is none.

### Housekeeping

The API now prefers `unknown` to `any`. `any` turns type checking off for the value, so this change may reveal type errors that were hidden.

We removed `prepareQuery`, `fuzzySearch` and `PreparedQuery`. Use `prepareFuzzySearch` instead:

```ts
// Old
let pq: PreparedQuery = prepareQuery(q);
fuzzySearch(pq, text);

// New
let fuzzy = prepareFuzzySearch(q);
fuzzy(text);
```

### Misc

- New `Plugin#removeCommand`, for plugins that let the user create commands.
- `SuggestModal#selectActiveSuggestion` is now public. Use it to give your modal another hotkey that picks the selected item.

## [v1.7.1](https://obsidian.md/changelog/2024-08-27-desktop-v1.7.1/)

_Early access: 2024-08-27. Public: 2024-10-16 (v1.7.4)_

- Installing a plugin now strips its inline source maps, so it is smaller and loads faster.

## [v1.7.0](https://obsidian.md/changelog/2024-08-08-desktop-v1.7.0/)

_Early access: 2024-08-08. Public: 2024-10-16 (v1.7.4)_

- Fixed `FileSystemAdapter#rmdir(dirPath, false)` always throwing an error for an empty folder.
- The container of a Markdown embed now has a `data-type` attribute with the subpath type.

## [v1.6.6](https://obsidian.md/changelog/2024-07-09-desktop-v1.6.6/)

_Early access: 2024-07-09. Public: 2024-07-18 (v1.6.7)_

- New `FileManager#trashFile` deletes a file the way the user chose in settings: to the system trash or to the `.trash` folder. Use it instead of `Vault#trash` and `Vault#delete`.
- New `Vault#getAllFolders`.

## [v1.6.0](https://obsidian.md/changelog/2024-05-09-desktop-v1.6.0/)

_Early access: 2024-05-09. Public: 2024-06-07 (v1.6.2)_

- The global `app` was removed from the types. It was already deprecated. Use `this.app` in your plugin, and pass it on to the code that needs it.
- `app.emulateMobile` now behaves more like a real device. For example, using a Node.js library shows a notice, so you can find such code before your users do.

## [v1.5.11](https://obsidian.md/changelog/2024-03-19-desktop-v1.5.11/)

_Early access: 2024-03-13. Public: 2024-03-19_

- Fixed `Workspace#revealLeaf` failing to focus the correct window.
- Since 1.5.9, a `SliderComponent` changes its value when the user releases the slider, not while it is dragged. Call `setInstant(true)` to get the old behavior. The function is new, so check that it exists first if your plugin supports older versions.

## [v1.5.7](https://obsidian.md/changelog/2024-02-20-desktop-v1.5.7/)

_Early access: 2024-02-20. Public: 2024-02-22 (v1.5.8)_

### `Plugin#onExternalSettingsChange`

This new callback runs when your `data.json` changes on disk, for example because another program or a sync service changed it. Use it to reload your settings.

### `Vault#getFileByPath` and `Vault#getFolderByPath`

`getAbstractFileByPath` has long confused plugin developers. Most of the time you know whether you want a file or a folder. Now you can ask for one, with no `instanceof` check on `TFile` or `TFolder`.

### `View#scope` is now public

Assign a `Scope` to it to have hotkeys that work while your view is active and focused.

### `getFrontMatterInfo`

This is now the standard way to find where the frontmatter ends and where the content of a note starts.

### `FileManager#getAvailablePathForAttachment`

If your plugin saves attachments, use this function. It returns a safe path and respects the user's attachment settings.

## [v1.5.1](https://obsidian.md/changelog/2023-11-29-desktop-v1.5.1/)

_Early access: 2023-11-29. Public: 2023-12-26 (v1.5.3)_

- **Breaking:** the legacy editor [was removed in 1.5.0](https://obsidian.md/blog/goodbye-legacy-editor/), and its API is now gone from the types: `MarkdownSourceView`, `Plugin#registerCodeMirror`, `Workspace#iterateCodeMirrors` and the `codemirror` event. Use `Plugin#registerEditorExtension` and the `Editor` interface.
- `Workspace#getLeafById`, `getLeftLeaf` and `getRightLeaf` are now typed as possibly `null`.
- New `Modal#setTitle` and `Modal#setContent`, and a `url-menu` event for the menu of an external link.

## [v1.4.10](https://obsidian.md/changelog/2023-09-11-desktop-v1.4.10/)

_Public: 2023-09-11_

- New `AbstractInputSuggest` adds suggestions to any input.
- New `files-menu` event, for the menu of several selected files. `file-menu` is for one file only.

## [v1.4.4](https://obsidian.md/changelog/2023-08-23-desktop-v1.4.4/)

_Early access: 2023-08-23. Public: 2023-08-31 (v1.4.5)_

- New `setTooltip`, the app's own helper for tooltips on any element.
- New `ProgressBarComponent` and `Setting#addProgressBar`.
- `FileManager#processFrontMatter` now takes `DataWriteOptions`, like the other `process` and `write` functions.

## [v1.4.0](https://obsidian.md/changelog/2023-07-26-desktop-v1.4.0/)

_Early access: 2023-07-26. Public: 2023-08-31 (v1.4.5)_

This version added **Properties**, which changed `CachedMetadata`:

- **Breaking:** `FrontMatterCache` is no longer a `CacheItem`, so it has no `position`. Use `CachedMetadata#frontmatterPosition`.
- Frontmatter now supports links. They are in `CachedMetadata#frontmatterLinks`. A `FrontmatterLinkCache` is a `Reference`, so it has no position in the text either. Include these links if your plugin follows links or updates them.
- The `tag`, `alias` and `cssClass` properties are deprecated in favor of `tags`, `aliases` and `cssclasses`. The property editor converts them, so your plugin may find a list where it used to find a string.

Also changed:

- `Vault#createFolder` now returns the new `TFolder`.
- `FileView#file` is now typed as possibly `null`.

## [v1.3.5](https://obsidian.md/changelog/2023-06-01-desktop-v1.3.5/)

_Public: 2023-06-01_

- New `MarkdownRenderer.render`, which takes `app` as its first argument. `MarkdownRenderer.renderMarkdown` is deprecated.
- The global `app` is now deprecated in the types.

## [v1.2.8](https://obsidian.md/changelog/2023-05-03-desktop-v1.2.8/)

_Early access: 2023-05-03. Public: 2023-05-24 (v1.3.4)_

- Do not build `app://local` URLs yourself. Use `Vault#getResourcePath` or `DataAdapter#getResourcePath`, which also work on mobile.

## [v1.2.5](https://obsidian.md/changelog/2023-04-20-desktop-v1.2.5/)

_Early access: 2023-04-20. Public: 2023-05-02 (v1.2)_

- `Platform` now has `isPhone`, `isTablet`, `isWin` and `isLinux`.
- `Plugin#registerCodeMirror` is deprecated.

## [v1.2.3](https://obsidian.md/changelog/2023-04-14-desktop-v1.2.3/)

_Early access: 2023-04-14. Public: 2023-05-02 (v1.2)_

- `Component#registerScopeEvent` and the `click` event of `Workspace` were removed from the types. For clicks, use `Component#registerDomEvent`.

## [v1.1.13](https://obsidian.md/changelog/2023-02-13-desktop-v1.1.13/)

_Early access: 2023-02-13. Public: 2023-02-22 (v1.1)_

- `TAbstractFile#parent` is now typed as possibly `null`, because the root folder has no parent.
- The `file` passed to `EditorSuggest#onTrigger` may now be `null`.

## [v1.1.10](https://obsidian.md/changelog/2023-01-10-desktop-v1.1.10/)

_Early access: 2023-01-10. Public: 2023-02-22 (v1.1)_

- Fixed `processFrontMatter` passing `null` for empty frontmatter, and failing on files with CRLF line endings.

## [v1.1.7](https://obsidian.md/changelog/2022-12-19-desktop-v1.1.7/)

_Early access: 2022-12-19. Public: 2022-12-23 (v1.1.9)_

- New `setCssStyles` and `setCssProps` on HTML and SVG elements, to set several styles or CSS variables in one call.

## [v1.1.3](https://obsidian.md/changelog/2022-12-09-desktop-v1.1.3/)

_Early access: 2022-12-09. Public: 2022-12-23 (v1.1.9)_

- The [Canvas spec](https://github.com/obsidianmd/obsidian-api/blob/master/canvas.d.ts) now says that a color is stored in one of two forms: a hex string such as `"#FFFFFF"`, or a number such as `"1"`. A number is a position in the palette, which themes can change with CSS variables.
- For themes: all the extended palette colors have an RGB variant, such as `--color-red-rgb` next to `--color-red`. Canvas and callouts use the RGB variants.

<a id="v111-2022-12-8--insider-build"></a>

## [v1.1.1](https://obsidian.md/changelog/2022-12-08-desktop-v1.1.1/)

_Early access: 2022-12-08. Public: 2022-12-23 (v1.1.9)_

- The `file-open` event now also fires when the user focuses a file card in a canvas.
- New `Workspace#activeEditor`, the component that manages the current editor: a Markdown view, or a file card in a canvas. It is `null` if there is no editor.

Together, these let a plugin work in Canvas with little change. If your plugin gets the editor like this, it works only in Markdown views:

```ts
let view = app.workspace.getActiveViewOfType(MarkdownView);

if (view) {
    let editor = view.editor;
    let file = view.file;
}
```

Use `activeEditor` instead:

```ts
let { activeEditor } = app.workspace;

if (activeEditor) {
    let editor = activeEditor.editor;
    let file = activeEditor.file;
}
```

## [v1.1.0](https://obsidian.md/changelog/2022-12-05-desktop-v1.1.0/)

_Early access: 2022-12-05. Public: 2022-12-23 (v1.1.9)_

### New Metadata API

`FileManager#processFrontMatter` reads, changes and saves the frontmatter of a note in one step. Change the object you are given. All the changes are saved at once:

```ts
app.fileManager.processFrontMatter(file, (frontmatter) => {
    frontmatter["key1"] = value;
    delete frontmatter["key2"];
});
```

### Breaking changes

- The `size` parameter was removed from `setIcon`. Set the CSS variable `--icon-size` on a parent element instead, for example `.parent-element { --icon-size: var(--icon-xs) }`. The sizes are `--icon-xs`, `--icon-s`, `--icon-m` and `--icon-l`.
- `editorCallback` and `editorCheckCallback` now receive a `MarkdownView` or a `MarkdownFileInfo`, so that editor commands work in a canvas. Check with `instanceof MarkdownView` before you use anything that only the view has.

### Improved

- New `Vault#process` reads, changes and saves a file in one step. Use it instead of `read` followed by `modify`, so that a change made in between is not lost.
- The `setTooltip` methods of components accept a tooltip position.
- `Plugin#registerHoverLinkSource` registers your view with the Page preview core plugin.
- Fixed `Editor#replaceSelection` not working right after a modal closes.

### Notable changes

- The plugin manifest supports an optional `fundingUrl`, shown to users who want to support your plugin.
- On macOS, scripts run from Obsidian can ask for access to the calendar.

## [v1.0.0](https://obsidian.md/changelog/2022-10-13-desktop-v1.0.0/)

_Public: 2022-10-13_

- `Workspace#getLeaf` can open a new tab, a new tab group or a new window. Prefer `getLeaf(Keymap.isModEvent(evt))`, where `evt` is the user's event, so that modifier keys work the same everywhere in the app.
- New `ColorComponent` and `Setting#addColorPicker`.
- The workspace is now saved to `workspace.json` in the config folder, not to `workspace`.
- The file explorer item that was right-clicked has the `.has-active-menu` class, and items of unordered lists contain a `.list-bullet`.
