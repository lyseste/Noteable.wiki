## [1.7.3] - 2026-03
### Added
- Custom delimiter `lines` option, `split:` allows you to set a custom delimiter to split a string into lines

### Improved
- Template field helper replaced with button link to wiki

Release notes will only be posted in [Releases](https://github.com/lyseste/Noteable/releases) going forward.

## [1.7.2] - 2026-02
### Added
- Custom delimiter parameter for template fields, `$(FieldName|join:)` allows you to set anything after `join:` as a delimiter to separate values from a list
- [Read more about how to use template fields here.](https://github.com/lyseste/Noteable/wiki/Home)

## [1.7.1] - 2026-01
### Improved
- Toggle button in settings to decide whether clear tab button should remove images or not
- Toggle button in settings to enable experimental features

### Added
- (Experimental) Template field which allows user to input template text with other text fields as variables to output complete text
- Use input variables like `$(FieldName)` to input data from another field into the template
- Use parameters like `$(Tab.FieldName)` to specify a field from another tab
- Use parameters like `$(FieldName|csv)` to convert a list from a note field into comma separated values
- [Read more about how to use template fields here.](https://github.com/lyseste/Noteable/wiki/Home)

## [1.7.0] - 2026-01
### Added
- Paste images into the current tab directly from clipboard
- Resize images by dragging the handle on the right
- Image size persists in browser memory, and is included when exporting and importing backups

---

## [1.6.3] - 2026-01
### Added
- Themes are now editable directly without creating a new theme, simply change the desired colors and click "Apply to current theme"
- New themes now included by default, old default theme replaced by a new dark theme, added a light theme

### Improved
- Reapply colors from a theme, without having to switch to a different theme and then back again, by using the "Reapply theme" button
- "Add theme" is now "Create new theme" to better reflect it's function, moved to bottom of page

### Fixed
- Imported themes are now applied upon import
- Selected colors persist even if not saved as a theme


## [1.6.2] - 2026-01
### Added
- Color themes: Save selected colors as theme, switch and manage themes, export, and import themes from file
- Select colors with HEX
- Prompt for updating app when new version is available

### Fixed
- Color-pickers no longer clickable outside box


## [1.6.1] - 2026-01
### Improved
- Hover effects on buttons

### Fixed
- Removed static css colors and replaced with variables
- Fixed linear gradients


## [1.6.0] - 2026-01
### Added
- Drop-down menu with Settings and About dialogs
- Color theme customization via Settings
- App info via About

### Improved
- Export and Import buttons moved to drop-down menu
- Less text in footer, moved to About

---

## [1.5.0] – 2025-09
### Added
- Version number synced from meta tag to UI
- Auto-resizing note fields (textarea)

### Improved
- Layout optimizations

### Fixed
- Tabs wrap to multiple rows instead of overflowing
- Textarea height resetting when switching tabs
- Background disappearing when scrolling long tabs
- PWA caching inconsistencies

---

## [1.4.0] – 2025-09
### Added
- Drag & drop reordering of fields
- Drag & drop tab reordering
- Search/filter inside tabs
- Inline SVG icons for edit and delete buttons

### Improved
- Styling improvements
- Better mobile and narrow-window ergonomics

---

## [1.3.0] – 2025-08
### Added
- Import / Export notebook as JSON
- Merge or replace behavior on import
- LocalStorage persistence

---

## [1.2.0] – 2025-08
### Added
- Multi-tab notebook
- Per-field copy buttons
- Label and textarea field types

---

## [1.1.0] – 2025-08
### Added
- Field rename and delete controls
- Clear-tab functionality (without deleting fields)

---

## [1.0.0] – 2025-08
### Initial features
- Single-tab local notebook
- Initial note fields
- Minimal dark UI design