# Nushu Patch Notes

This branch carries the NGP-local edits that were previously vendored directly
under `platform-shell/addons/onscreenkeyboard`.

Branch: `ngp-onscreenkeyboard-edits`

## Functional Changes

- Keep keyboard button focus stable after release so console navigation can
  keep deterministic focus anchors.
- Convert helper scripts that do not need tree membership from `Node` to
  `RefCounted`.
- Add `set_target_control()` and `clear_target_control()` so the platform shell
  can route text input to a specific control.
- Apply text keys directly to `LineEdit` targets, including selection
  replacement, backspace, cursor movement, and explicit `text_changed`
  emission.
- Add `special-action` key support and built-in `clear_text` handling.
- Add grid metadata on generated keys for platform navigation policy.
- Load icon textures from files at runtime instead of preloading them, allowing
  the addon to survive symlinked/shared addon layouts.
- Disconnect root size signals and clear cached references in `_exit_tree()`.

## NGP Assets

- `customize/keyboardLayouts/keyboard_layout_shoes_rename.json` is the
  NGP-specific layout used by the shell's shoe rename flow.
- Godot `.uid` and `.import` metadata currently match the previous
  `platform-shell` vendored copy. Review these before committing upstream if the
  fork should stay engine-version-neutral.

## Repository Note

The main NGP repository is GitLab-controlled while this fork currently lives on
GitHub. Until the fork is imported or mirrored into GitLab, the clone at
`third-party/godot/repos/Godot-Onscreen-Keyboard/` is local-only and ignored by
the parent repository.
