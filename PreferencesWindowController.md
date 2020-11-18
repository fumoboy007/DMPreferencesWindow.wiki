# PreferencesWindowController

``` swift
public class PreferencesWindowController: NSWindowController, PreferencePaneSelectionControllerDelegate
```

## Inheritance

`NSWindowController`, `PreferencePaneSelectionControllerDelegate`

## Initializers

### `init(preferencePaneViewControllers:)`

``` swift
public convenience init(preferencePaneViewControllers: [NSViewController & PreferencePane & ToolbarItemImageProvider])
```

## Methods

### `showWindow(_:)`

``` swift
public override func showWindow(_ sender: Any?)
```

### `showWindow(selecting:)`

``` swift
public func showWindow(selecting preferencePaneIdentifier: PreferencePaneIdentifier)
```
