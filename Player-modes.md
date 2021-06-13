# Persist mode

Persist allows you to use a single-use command such as `/cprivate` or `/cinfo` multiple times in a row, allowing you to very quickly protect a room of chests, doors or any other block.

- **Command:** `/lwc mode persist` or `/cpersist` (first time for the activation and a second time to deactivate it = toggle)

- **Permission:** `lwc.mode.persist`

# Nolock mode

This mode will override the auto protection: if you activate it, all placed must be manually protected, unless the ["autoprotect" option](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Permissions#autoprotect) in the `core.yml` for this block.

- **Command:** `/lwc mode nolock` or `/cnolock` (first time for the activation and a second time to deactivate it = toggle)

- **Permission:** `lwc.mode.nolock`

# Nospam mode

By default, if a player place a block and the ["autoprotect" option](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Permissions#autoprotect) for this block is activated in the `core.yml`, he gets a message about this new protection. This may mass in the chat, so these messages are deactivatable with this mode.

- **Command:** `/lwc mode cnospam` or `/nospam` (first time for the activation and a second time to deactivate it = toggle)

- **Permission:** `lwc.mode.nospam`

# Droptransfer mode