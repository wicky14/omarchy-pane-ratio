# Pane Ratio

English | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

Pane Ratio is an Omarchy bar plugin for choosing Dwindle, Scrolling, or Floating per workspace, remembering a left-to-right ratio, and applying that ratio whenever Dwindle is safe to adjust.

![Pane Ratio on an empty Omarchy workspace](assets/pane-ratio-empty-workspace.webp)

## What it does

- Offers `1:3`, `1:2`, `1:1`, `2:1`, and `3:1` presets from a compact bar panel.
- Targets either the active workspace or any other numbered/named workspace, so a rule can be prepared before you switch to it.
- Explicitly switches the targeted workspace between Dwindle, Scrolling, and Floating, and persists the choice in Omarchy's native workspace-layout state. Floating is available on numbered workspaces.
- Saves the selected ratio even when the workspace has zero or one tiled window.
- Automatically applies the saved ratio when a second tiled window appears.
- Pauses without changing geometry when three or more tiled windows are present, then resumes after the workspace returns to two.
- Switches a safe two-pane Dwindle split between left/right and top/bottom without rearranging larger trees.
- Detects and highlights the current preset, or shows `Custom` after manual resizing.
- Ignores floating windows.
- Refuses ambiguous layouts instead of guessing.
- Stores per-workspace intentions under `~/.local/state/omarchy-pane-ratio/`; it does not edit Hyprland configuration.
- Works in both horizontal and vertical Omarchy bars.

Automatic application deliberately supports exactly two horizontal, ungrouped, non-fullscreen windows on a Dwindle workspace. Scrolling and multi-level Dwindle trees need different semantics and are not silently approximated.

Positive-ID workspaces are tracked by their numeric ID even if their display name changes. Hyprland named workspaces are tracked by their exact name: renaming one leaves the old rule dormant, and deliberately reusing that exact name reactivates its ratio and layout rule. Special and unclassifiable workspaces are read-only in the panel.

## Install

```bash
omarchy plugin add https://github.com/wicky14/omarchy-pane-ratio.git --enable
```

No setup script or Hyprland reload is required. The backend runs directly from the installed plugin directory. The plugin id stays `io.github.r404r.pane-ratio` (inherited from upstream), so the checkout lives in `~/.config/omarchy/plugins/io.github.r404r.pane-ratio`; use that id for updates and removal.

## Update

```bash
omarchy plugin update io.github.r404r.pane-ratio
```

An update fast-forwards the plugin's git checkout, re-validates the plugin, and reloads the shell plugins; no Hyprland reload is needed. It shows the pending diff and asks for confirmation unless `--yes` is passed, and it is refused when the checkout cannot fast-forward, for example because of local changes. Saved ratios and workspace-layout choices are kept, and changes to `~/.config/omarchy-pane-ratio/presets.json` are still picked up on the next panel open.

If the plugin was installed from `r404r/omarchy-pane-ratio` before 0.6.0, its checkout still tracks upstream, which has no 0.6.0 release, so `omarchy plugin update` will report it as up to date. Repoint the remote once, then update:

```bash
git -C ~/.config/omarchy/plugins/io.github.r404r.pane-ratio \
  remote set-url origin https://github.com/wicky14/omarchy-pane-ratio.git
omarchy plugin update io.github.r404r.pane-ratio
```

Removing and re-adding from the URL above also works, since removal keeps your saved state.

## Requirements

- Omarchy Quattro's plugin runtime.
- Hyprland with the Lua API and `hyprctl`.
- Python 3; the backend uses only the standard library.

No additional Python package, privileged command, background service, or network access is required.

## Remove

```bash
omarchy plugin remove io.github.r404r.pane-ratio
```

Removal needs no `sudo` and leaves no Hyprland binding or setup block behind. Saved ratio intentions, custom presets in `~/.config/omarchy-pane-ratio/presets.json`, and Omarchy's per-workspace layout choices remain as user state. Remove `~/.local/state/omarchy-pane-ratio/` manually only if you also want to discard the saved ratios.

## Use

Click the Pane Ratio icon, then choose a target workspace and a preset. The rule belongs to the targeted workspace; it defaults to the active one and can be selected before the second window exists.

Keyboard controls inside the panel:

- `1`–`9`: choose the preset at that position (the default list uses `1`–`5`)
- `W`: open the target-workspace list
- `F`: switch to the selected workspace when it is not the active one
- `D`: forget the targeted workspace's rule
- `S`: switch two panes between left/right and top/bottom
- `L`: cycle the targeted workspace between Dwindle, Scrolling, and Floating
- `R`: refresh
- Arrow keys and Enter: navigate and apply
- Escape: close

`Waiting` means the intention is saved and needs a second tiled window. `Paused` means the rule is retained but the current topology is unsafe to change. The plugin never changes a three-window tree by approximation. A workspace that is not active is read-only except for its small ratio and layout rules; press `F` to switch to it first when a ratio needs live geometry.

Upgrading from 0.4 migrates ratio state to schema 2 on first use. Canonical positive-number keys keep working as numeric workspace IDs. Old nonnumeric keys remain inactive until you explicitly save a ratio on the intended named workspace; the panel reports `migration_required` instead of guessing. Schema 2 is not readable by 0.4, so restore a pre-upgrade copy of `intents.json` before rolling back to 0.4.

The Dwindle and Scrolling buttons mirror Omarchy's `Super+L` workspace-layout choice, but are explicit instead of blindly toggling. The Floating button applies the same workspace-layout state and is limited to numbered workspaces; named and special workspaces reject it. The choice is written to `~/.local/state/omarchy/workspace-layouts/`, the same location Omarchy reloads on startup. A saved ratio pauses in Scrolling and Floating, and resumes when the workspace returns to Dwindle and has a safe two-pane topology.

The split button mirrors Omarchy's `Super+J` “Toggle window split” for the plugin's deliberately narrower two-pane case. A top/bottom split pauses a saved left/right ratio; switching back to left/right automatically reapplies that saved ratio. Workspace layout and Dwindle split direction are separate controls.

## Custom presets

The five defaults can be replaced without editing the plugin. Create
`~/.config/omarchy-pane-ratio/presets.json`:

```json
{
  "schemaVersion": 1,
  "presets": ["1:3", "1:2", "1:1", "5:3", "2:1", "3:1"]
}
```

Use one to nine ratios. Each side must be an integer from 1 through 20. Ratios are reduced to canonical form, so write `1:1` instead of `2:2` when that ratio is already saved. Close and reopen the panel after changing the file; the event service reads it again on its next reconciliation. A saved ratio removed from the preset file is retained but paused until it is restored or forgotten.

## Safety model

- Ratio arguments are a fixed allowlist; arbitrary commands and arbitrary Lua are rejected.
- Ratio state and Omarchy-compatible workspace layout rules are bounded, allowlisted, symlink-resistant, and atomically replaced. The ratio-state directory is private (`0700`); state and rule files use `0600` without changing permissions on Omarchy's shared layout directory.
- `hyprctl` output is parsed as bounded JSON with timeouts and schema checks.
- Workspace, window addresses, focus, and layout are checked twice before applying.
- The atomic Lua guard rechecks the window set, focus, Dwindle layout, split bias, groups, fullscreen state, and horizontal geometry immediately before dispatch. Pseudotile is not treated as a separate policy flag because Hyprland's Lua window API does not expose it; the same geometry eligibility applies.
- The resulting geometry is read back and verified.
- A lightweight Omarchy QML service reacts to relevant Hyprland events with a 140 ms debounce and one in-flight request. Transient failures retry after 250, 500, and 1000 ms, then stop; there is no polling, privileged command, network access, or user configuration write.

## Development

```bash
python -m unittest discover -s tests -v
omarchy plugin validate .
qmllint -I "$OMARCHY_PATH/shell" BarWidget.qml Panel.qml PaneRatioProtocol.qml ReconcileScheduler.qml PaneRatioService.qml
```

## License

MIT
