You can provide arguments to the Gale executable in order to do certain actions before opening the app.

| Argument | Description |
| :--- | :--- |
| `--game <slug>`<br>`-g <slug>` | Sets the active game, specified by its URL slug on thunderstore, e.g `lethal-company`. Any other arguments are "ran" after this one. If omitted, the last selected game is used. |
| `--profile <name>`<br>`-p <name>` | Sets the active profile for the active game. If omitted, the last selected profile is used. |
| `--install <path>`<br>`-i <path>` | Installs a local mod from a zip archive in the active profile. If a local mod with the same name is already installed, it is overriden. Any missing dependencies are installed first, which may require downloads. |
| `--launch`<br>`-l` | Launches the active game with the active profile. |
| `--no-gui` | Stops the app from running after all console arguments have been resolved. |

> [!NOTE]
> While these options will continue to be supported, there aren't any planned expansions to Gale's CLI in favor of dedicated tools like [Thunderstore CLI](https://github.com/thunderstore-io/thunderstore-cli) and [tempest](https://github.com/Kesomannen/tempest). If you have more complicated use cases, consider using one of those instead.
