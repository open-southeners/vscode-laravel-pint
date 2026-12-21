# Laravel Pint for VS Code

![demo](https://github.com/open-southeners/vscode-laravel-pint/blob/main/images/demo.gif?raw=true)

[![test CI](https://github.com/open-southeners/vscode-laravel-pint/actions/workflows/test.yml/badge.svg)](https://github.com/open-southeners/vscode-laravel-pint/actions/workflows/test.yml) [![publish CI](https://github.com/open-southeners/vscode-laravel-pint/actions/workflows/publish.yml/badge.svg)](https://github.com/open-southeners/vscode-laravel-pint/actions/workflows/publish.yml) [![codecov](https://codecov.io/gh/open-southeners/vscode-laravel-pint/branch/main/graph/badge.svg?token=5M9M8VDLEV)](https://codecov.io/gh/open-southeners/vscode-laravel-pint) [![Visual Studio Marketplace](https://img.shields.io/badge/marketplace-0277D4?label=vscode)](https://marketplace.visualstudio.com/items?itemName=open-southeners.laravel-pint&ssr=false) [![Open VSX Rating](https://img.shields.io/open-vsx/rating/open-southeners/laravel-pint?logo=vscodium&logoColor=%23fff)](https://open-vsx.org/extension/open-southeners/laravel-pint/reviews) [![Open VSX Downloads](https://img.shields.io/open-vsx/dt/open-southeners/laravel-pint?logo=vscodium&logoColor=%23fff)](https://open-vsx.org/extension/open-southeners/laravel-pint)

**This extension is NOT official from the Laravel team.** [Take a look into the official project](https://github.com/laravel/pint).

Integrates Laravel Pint into your VSCode projects for automatic code formatting.


## Tusk PHP

Looking for PHP language support? Try [Tusk PHP](https://marketplace.visualstudio.com/items?itemName=open-southeners.tusk-php) for code completion, navigation, diagnostics, and more. <a href="vscode:extension/open-southeners.tusk-php">Open Tusk PHP in VS Code</a>.

## Getting started

1. Install the extension (it will automatically enable only for PHP files when the extension is enabled) 
2. Run the following command in a terminal or console at your project's path:

```sh
composer require laravel/pint --dev
```

3. Finally, save any file and it will format it for you (remember to set up). Or press `Ctrl + Shift + P` on Windows/Linux (`Cmd + Shift + P` on Mac OS) and type _"Format document using Laravel Pint"_ this will format the current opened file.

## Features

- `pint.json` autocompletion and validation
- Formatter for PHP and Blade files that uses Laravel Pint locally, globally, through plain Docker containers, or within Docker using [Laravel Sail](https://laravel.com/docs/12.x/sail)
- Format workspace files command to format all **current active workspace PHP and Blade files**

Blade formatting is opt-in: enable `laravel-pint.formatBlade` (per workspace folder) to format `*.blade.php` files and include them when formatting the workspace. It requires Laravel Pint 1.30.0 or newer, which formats Blade through Prettier, so Node.js must be available wherever Pint runs (including Docker and Sail containers). The extension checks that the resolved Pint executable supports `--blade` and skips Blade files with older releases.

## Docker

If your PHP project runs inside a regular Docker container instead of Laravel Sail, enable `laravel-pint.runInDocker` and configure:

- `laravel-pint.dockerExecutablePath`
- `laravel-pint.dockerContainerName`
- `laravel-pint.dockerContainerRootPath`

The extension will execute Pint through the configured container CLI and map workspace paths into the configured container root. Use `docker` on macOS/Linux when it is available on PATH, `docker.exe`/`docker.cmd` or an absolute Docker path on Windows, or a Docker-compatible CLI such as `podman`.

## Partners

[![skore logo](https://github.com/open-southeners/partners/raw/main/logos/skore_logo.png)](https://getskore.com)

## License

**Logo (icon) is property of Laravel Team or Laravel Pint project.**

This project is open-sourced software licensed under the [MIT license](LICENSE.md).
