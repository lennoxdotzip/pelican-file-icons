# Changelog

All notable changes to this project will be documented in this file. Entries are grouped by
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) type, and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3](https://github.com/lennoxdotzip/pelican-file-icons/compare/v1.0.2...v1.0.3) (2026-12-06)

### Miscellaneous Chores

* **plugin:** move the website and update URLs from `hub.pelican.dev` to [pelican.dev](https://pelican.dev/plugins/file-icons), which Pelican is retiring ([bfe5df2](https://github.com/lennoxdotzip/pelican-file-icons/commit/bfe5df2))
  * install this update and future updates keep showing up in **Admin → Plugins** as before; nothing else to change

## [1.0.2](https://github.com/lennoxdotzip/pelican-file-icons/compare/v1.0.1...v1.0.2) (2026-11-16)

### Miscellaneous Chores

* **plugin:** link the plugin website to its [Plugin Hub page](https://pelican.dev/plugins/file-icons) ([eb430a0](https://github.com/lennoxdotzip/pelican-file-icons/commit/eb430a0))

## [1.0.1](https://github.com/lennoxdotzip/pelican-file-icons/compare/v1.0.0...v1.0.1) (2026-11-16)

### Features

* **settings:** explain the three folder icon options ([3831731](https://github.com/lennoxdotzip/pelican-file-icons/commit/3831731))

### Bug Fixes

* deliver updates through the [Pelican Plugin Hub](https://pelican.dev/plugins/file-icons) ([2f16403](https://github.com/lennoxdotzip/pelican-file-icons/commit/2f16403))

### Documentation

* point installation and updates to the Plugin Hub ([e66256e](https://github.com/lennoxdotzip/pelican-file-icons/commit/e66256e))

### Continuous Integration

* stop publishing a separate update feed with releases ([6c579c9](https://github.com/lennoxdotzip/pelican-file-icons/commit/6c579c9))

## [1.0.0](https://github.com/lennoxdotzip/pelican-file-icons/releases/tag/v1.0.0) (2026-11-16)

### Features

* show VS Code file and folder icons in the server file manager, in the folder list and in the search results ([03cafed](https://github.com/lennoxdotzip/pelican-file-icons/commit/03cafed))
  * two icon themes: **Material Icon Theme** 5.40.0 and **Datapack Icons** 5.0.0 by FuncFusion
  * **Automatic** mode: Datapack Icons on Minecraft servers, Material Icon Theme everywhere else
  * icons are matched exactly like in VS Code, including Material's framework icons and custom file and folder icons in VS Code syntax
  * extra icons for game-server files such as `.nbt`, `.schem`, `.sk`, `.vdf` and SourceMod plugins
  * files without a known name or extension get an icon based on the file type Wings detects
  * settings with a live preview of both themes
  * icons are part of the page, so large folders load without extra requests
  * English and German translations
* **data:** generate icon data from Material Icon Theme, Datapack Icons and VS Code ([c9050f9](https://github.com/lennoxdotzip/pelican-file-icons/commit/c9050f9))
* **profile:** let users choose their own icon theme in the **File icons** profile tab; admins set the default and can turn the choice off ([1c29933](https://github.com/lennoxdotzip/pelican-file-icons/commit/1c29933))
* enable one-click updates from the panel's plugin list ([e9577f4](https://github.com/lennoxdotzip/pelican-file-icons/commit/e9577f4))
