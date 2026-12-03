# Dropdown Cascade · Flutter dependent menus

**Pick a category, and the next menu shows only the options that belong to it.** This Arabic right-to-left Flutter form demonstrates dependent selections with GetX.

![Illustrated walkthrough: the two linked menus in this repo, followed by a proposed three-level API version](./docs/cascading-dropdowns-demo.svg)

*The graphic uses sample labels. Its API scenes explain an extension, not live behavior in this repository.*

## What the demo does

| Field | Where its options come from |
| --- | --- |
| **Category** | A local list of main categories. |
| **Subcategory** | The local list associated with the selected category; no choices are shown before a parent is selected. |
| **Priority** | Its own local list. Changing a category does not make Priority a third dependent menu. |

Select a category, open the subcategory menu, then select a different category to see the options change. The current prototype updates the list but can leave the previous subcategory hint visible; clearing that selection is a useful next fix.

## How to extend it to API-backed menus

1. **Select a parent.** Clear the selections and options in all lower levels.
2. **Load its immediate children.** Send the selected parent ID to your endpoint, show loading/error/empty states, and ignore stale responses if the selection changes again.
3. **Repeat for the next level.** For example, Country → City → District. The same relationship can be repeated for additional levels.

The checked-in source uses local lists. It does not call endpoints or implement an unlimited hierarchy.

## Run the legacy demo

Use a Flutter release with a Dart SDK in this project's range: **2.17.6 or later, below 3.0**.

```bash
flutter pub get
flutter run
```

[Read the form source](./lib/main.dart). The behavior above was reviewed from source; the app was not run on current Flutter.
