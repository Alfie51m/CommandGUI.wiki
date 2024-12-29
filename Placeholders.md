# CommandGUI Placeholder Documentation

CommandGUI supports placeholders for customizing messages and commands dynamically. These placeholders allow you to personalize messages and execute commands with dynamic values, making the plugin more versatile and user-friendly.

---

## Available Placeholders

Below is a list of supported placeholders and their usage:

### General Placeholders

| **Placeholder**  | **Description**                                         | **Example**                          |
|-------------------|---------------------------------------------------------|--------------------------------------|
| `%player%`        | Replaced with the name of the player interacting with the GUI. | `"give %player% diamond 1"` → `"give Steve diamond 1"` |
| `%name%`          | Replaced with the name of the item clicked in the GUI.  | `"You used %name%"` → `"You used Heal"` |
| `%time%`          | Replaced with the remaining cooldown time (in seconds). | `"Wait %time% seconds"` → `"Wait 30 seconds"` |

---

## Using Placeholders in Commands

Placeholders can be used in the `command` field of the `config.yml`. This allows commands to dynamically target the player interacting with the GUI.

### Example Configuration with Placeholders

```yaml
gui-items:
  - slot: 0
    name: "&aSpawn"
    command: "spawn"
    item: "COMPASS"
    run-as-player: true
    cooldown: 0
    lore:
      - "&7Teleport to spawn"
  - slot: 1
    name: "&cHeal"
    command: "heal %player%"
    item: "GOLDEN_APPLE"
    run-as-player: false
    cooldown: 30
    lore:
      - "&7Heal yourself instantly."
  - slot: 2
    name: "&bDiamond"
    command: "give %player% diamond 1"
    item: "DIAMOND"
    run-as-player: false
    cooldown: 60
    lore:
      - "&7Receive a free diamond!"
      - "&7This command runs as console."
```

---

## Using Placeholders in Language Files

Placeholders can also be used in messages in the `lang` files (e.g., `en_us.yml`). This is useful for customizing feedback messages that include dynamic data.

### Example Language File with Placeholders

```yaml
messages:
  cooldown_active: "You must wait %time% seconds to use %name% again."
  verbose_message: "[CommandGUI] %player% used %name%."
  book_given: "You gave a CommandGUI Book to %player%!"
  player_not_found: "Player %player% not found!"
```

---

## Placeholder Limitations

- Placeholders must match the exact format (`%placeholder%`) to function correctly.
- Unsupported placeholders or typos will be displayed as plain text.
- Custom placeholders beyond `%player%`, `%name%`, and `%time%` are not supported natively but can be added via PlaceholderAPI integration (future feature).

---

## Tips for Customization

- Use `%player%` in commands to target the player directly (e.g., `heal %player%`).
- Utilize `%time%` in cooldown messages to inform players about their wait time.
- Combine placeholders for dynamic feedback in verbose mode, such as `[CommandGUI] %player% clicked %name%`.

---

For additional questions or suggestions, feel free to contact support or submit a feature request.