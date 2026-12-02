# Changelog

This CHANGELOG explains breaking changes to the API, and additions that need some context. It is not a full list of changes: each version has only the changes that matter most to plugin developers, and a version with nothing to explain is left out. The versions are those of the Obsidian app. There may be no package version for a version listed below. Each heading links to the release notes of that version. You need a [Catalyst license](https://obsidian.md/help/catalyst) to install an early access version of the app, but not to use its API types.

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

## [v1.7.0](https://obsidian.md/changelog/2024-08-08-desktop-v1.7.0/)

_Early access: 2024-08-08. Public: 2024-10-16 (v1.7.4)_

- Fixed `FileSystemAdapter#rmdir(dirPath, false)` always throwing an error for an empty folder.
- The container of a Markdown embed now has a `data-type` attribute with the subpath type.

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
