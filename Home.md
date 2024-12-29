

# CommandGUI Plugin Documentation

Welcome to the **CommandGUI** plugin wiki! This plugin offers a customizable graphical interface for executing commands on your server. Whether you want to add items with unique commands, cooldowns, or multi-language support, CommandGUI is the perfect solution for enhancing your server's functionality.

---

## Features

- **Customizable GUI**: Add items with custom names, commands, descriptions, and cooldowns.
- **Knowledge Book Integration**: Use a Knowledge Book to open the GUI instantly.
- **Permission Control**: Fine-grained permissions for accessing the GUI, bypassing cooldowns, and executing commands.
- **Multi-Language Support**: Support for multiple languages with customizable language files.
- **Dynamic or Fixed GUI Size**: Automatically adjust the GUI size or set a fixed layout.
- **Update Checker**: Built-in update checker to notify you of new plugin versions.

---

## Commands

| **Command**                | **Description**                                             | **Permission**          |
|----------------------------|-------------------------------------------------------------|-------------------------|
| `/commandgui`              | Opens the Command GUI.                                      | `commandgui.use`        |
| `/commandgui book`         | Gives the player a Knowledge Book to access the GUI.        | `commandgui.book`       |
| `/commandgui give <player>`| Gives the specified player a Knowledge Book.                | `commandgui.give`       |
| `/commandgui reload`       | Reloads the plugin's configuration and language files.      | `commandgui.reload`     |
| `/commandgui help`         | Displays a list of available commands with descriptions.    | `None`                  |

### Aliases
- `/cg`: An alias for `/commandgui` and all its subcommands.

---

## Permissions

| **Permission**          | **Description**                                       | **Default** |
|--------------------------|-------------------------------------------------------|-------------|
| `commandgui.use`         | Allows players to open the Command GUI.               | OP          |
| `commandgui.book`        | Allows players to receive the Knowledge Book.         | OP          |
| `commandgui.give`        | Allows giving the Knowledge Book to other players.    | OP          |
| `commandgui.reload`      | Allows reloading the plugin configuration.            | OP          |

| `commandgui.bypass`      | Bypasses cooldowns for GUI items.                     | OP          |

---

## Configuration

The `config.yml` file provides flexibility to customize the GUI and plugin behavior. Below are the key options:

### General Settings
- **`language-file`**: Specify the active language file (default: `en_us.yml`).
- **`verbose-mode`**: Enable or disable detailed logging for item usage.
- **`gui-size-mode`**: Set to `dynamic` (adjusts size automatically) or `fixed` (fixed-size GUI).

### Example Configuration
```yaml
# General settings
language-file: "en_us.yml"  # Default language file. Changing languages will break existing CommandGUI books!
verbose-mode: false # Set to true to enable verbose messages globally for all items (default fallback)
gui-size-mode: "dynamic" # Options: "dynamic", "fixed"

gui-items:
  - slot: 0
    name: "&aGo to Spawn"
    command: "spawn"
    item: "COMPASS"
    run-as-player: true
    cooldown: 0 # No cooldown
    verbose: true # Always log interaction for this item
    lore:
      - "&7Click to teleport to spawn"

  - slot: 1
    name: "&cHeal"
    command: "heal"
    item: "GOLDEN_APPLE"
    run-as-player: true
    cooldown: 30 # 30 seconds cooldown
    verbose: false # Never log interaction for this item
    lore:
      - "&7Click to heal yourself"

  - slot: 2
    name: "&bDiamonds"
    command: "give %player% diamond 1"
    item: "DIAMOND"
    run-as-player: false
    cooldown: 60 # 60 seconds cooldown
    # No verbose field; falls back to global verbose-mode
    lore:
      - "&bReceive a diamond!"
      - "&3This is a server reward."
```

---

## Language Files

Language files are stored in the `lang` directory inside the plugin folder. The plugin uses the file specified by the `language-file` setting in `config.yml`.

### Example Language File (en_us.yml)
```yaml
# Please do NOT use color codes unless stated otherwise.
# %player% will be replaced with the player's name. %name% will be replaced by the item used.
# %time% will be replaced with the remaining cooldown time.

messages:
    no_permission: "You do not have permission to use this command."
    only_players: "[CommandGUI] Only players can use this command!"
    reload_success: "CommandGUI configuration reloaded!"
    book_given: "You gave a CommandGUI Book to %player%!"
    book_received: "You have been given a CommandGUI Book"
    player_not_found: "Player %player% not found!"
    invalid_usage: "Invalid usage! Usage: /cggive <player>"
    gui_title: "&aCommandGUI" # Can edit color
    book_name: "&aCommandGUI Book" # Can edit color
    book_description: "&7Right-click to open the Command GUI." # Can edit color
    cooldown_active: "You must wait %time% seconds to use this again."
    verbose_message: "[CommandGUI] %player% used %name%"
    invalid_subcommand: "Invalid subcommand. Use /commandgui [book|give <player>|reload]."
```

---

## Compiling the Plugin

To compile the plugin, follow these steps:

1. **Clone the Repository**: 
   ```bash
   git clone https://github.com/Alfie51m/CommandGUI.git
   cd CommandGUI
   ```

2. **Ensure You Have [Maven](https://maven.apache.org/download.cgi) Installed**: 
   Download and install [Maven](https://maven.apache.org/download.cgi) if it’s not already installed.

3. **Compile the Plugin**: 
   Run the following command in the project directory:
   ```bash
   mvn clean package
   ```

4. **Find the Compiled Plugin**: 
   After a successful build, the compiled `.jar` file will be in the `target` directory.

5. **Deploy the Plugin**:
   Place the `.jar` file into your server's `plugins` folder and restart the server.

---

## Support

If you encounter any issues or have feature requests, feel free to create a [GitHub issue](https://github.com/Alfie51m/CommandGUI/issues)