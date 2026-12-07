# VHUB — Arena Debug Menu v29.0 split archive

## Files

- `Assembling` — Wave entry point. Fetches the two source components from this repository.
- `UiTemplates` — UI construction, controls, visual styling, and info-page source.
- `ScriptFunctions` — configuration/state setup plus ESP, targeting, aim, and runtime source.

## Install in GitHub

Upload these three extensionless files to the root of:

`https://github.com/VNDev22/VHUB/tree/main`

The names and capitalization must match exactly:

- `Assembling`
- `UiTemplates`
- `ScriptFunctions`

## Wave launch command

```lua
loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/VNDev22/VHUB/refs/heads/main/Assembling"
))()
```

## Architecture note

The original v29.0 source uses shared lexical locals across its UI and feature code.
To preserve its existing behavior during this split, `ScriptFunctions` returns the
functional source segments and `UiTemplates` returns the UI source segment. `Assembling`
places those segments back in their original execution order and compiles them as one
client-side Luau chunk. This keeps the three-file repository layout without breaking
callbacks that share local state.

Wave's `loadstring(game:HttpGet(...))()` launch fetches source from GitHub at startup;
the script logic executes on the client after download. An internet connection is
therefore required for launch. No server scripts or external service endpoints are
introduced by this package.

The original `script.Destroying` cleanup hook is guarded because a Wave loadstring
execution context may not have a Roblox `script` instance.
