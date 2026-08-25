## Available Commands

Server administrators can use the following commands to inspect and configure the mod. Tab-completion is fully supported in-game.

### Command Prefix

All commands use the following base prefix:

```
/xporbext
```

### Status Overview

Displays the current configuration and status of the mod.

* Syntax: `/xporbext status`
* Arguments: None

### Get commands

Retrieves the current value of a specific configuration property.

* Syntax: `/xporbext get <amount|depletion|target>`
* Arguments:
  - `amount`: Displays the amount of levels or experience points drained when interacting with the Sculk Catalyst.
  - `depletion`: 
    - `Allow`: A Bottle o’ Enchanting is generated as long as at least 1 experience point can be extracted as an orb.
    - `Deny`: If the specified `amount` cannot be fully extracted, the experience points are returned to the player as orbs instead.
  - `target`: Displays the current drain target (either levels or experience points).

### Set commands

Updates the value of a specific configuration property.

* Syntax: `/xporbext set <mod|amount|depletion|target> <value>`
* Arguments:
  - `mod`: Enables or disables the mod’s functionality. If disabled, players cannot interact with the Sculk Catalyst.
    - `value`: `enable` or `disable`
  - `amount`: Specifies the amount of levels or experience points drained when interacting with the Sculk Catalyst.
    - `value`: An integer greater than 0.
  - `depletion`: Specifies whether to generate a Bottle o’ Enchanting even if the player has less than the specified `amount`.
    - `value`: `allow` or `deny`
  - `target`: Specifies the current drain target.
    - `value`: `level` or `xp`

### Add commands

Adds a specified value to the current configuration property (useful for adjusting numeric settings).

* Syntax: `/xporbext add <amount> <value>`
* Arguments:
  - `amount`: The target configuration property to update (currently supports `amount`).
    - `value`: An integer. Can be negative to subtract. If the resulting value is less than or equal to 0, or exceeds the maximum integer limit, the command will fail.
