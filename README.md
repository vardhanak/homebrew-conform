<p align="center"><img src="https://raw.githubusercontent.com/vardhanak/conform/main/assets/icon.png" width="128" alt="Conform icon"></p>

# Homebrew tap for Conform

[Conform](https://github.com/vardhanak/conform) reduces files to a size limit and converts them
between formats, directly from Finder. All processing happens on your Mac.

```bash
brew install vardhanak/conform/conform
conform setup
```

`conform setup` adds Conform to the Quick Actions menu in Finder. Homebrew does not allow a
formula to change Finder menus during installation, so this step is run separately.

To update, run `brew upgrade conform`. To uninstall, run `conform uninstall`, then
`brew uninstall conform`.

The formula here is updated with each Conform release.
