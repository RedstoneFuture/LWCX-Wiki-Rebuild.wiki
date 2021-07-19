# Info

**Command:** `/lwc -info`

**Alias:** `/lwc -i`, `/lwci`

**Permission:** `lwc.info`

**Desc:** Punch a protection to view information on it. For some block details you need access to the block.

# Limits

**Command:** `/lwc -info limits`

**Alias:** `/lwc -i limits`, `/climits`

**Desc:** View the number of protections you own, and the number you are allowed to create.

# Create A protection

In the `core.yml` you can add custom blocks to enable the manual block protection and optional the auto protection with block place. The full instruction to the block configuration you found [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Configuration#blocks). Blocks there aren't register in this config part can't protect.

All blocks you can protect **with different types with various behaviors** for other people there want to interact with it:

| Protection | Description | one of the Commands |
|:---|:---|:---|
| [Private](#private-protection) | Only you can access the protection. | `/cprivate` |
| [Password](#password-protection) | The protection has a set password. You need to enter it each time you log in. This can of course be shared with other players to open it too. | `/cpassword <password>` |
| [Public](#public-protection) | Anyone can access the protection. | `/cpublic` |
| [Donation](#donation-protection) | Anyone can put things into this protection, but won't be able to take anything out. | `/cdonation` |
| [Display](#display-protection) | The contents of the protection may be viewed by others, but they will not be able to put anything in or take anything out. | `/cdisplay` |

If a player define her own protection, in all types only he is the owner of the block. He and players with a staff permission can change the protection type. It's also able to define the access for other peoples.

> **Tipp:** You can remove the protection of a block with the `/lwc -remove protection` command. [» more infos](https://github.com/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Commands#remove-protection)

> **Note:** If you protect a iron door / iron trapdoor (not dependent on the protection type) you can open and close it with right click too. By defaut, if you protect one door of a douple door, LWC will open both doors together for you. But it's saver to protect booths doors seperately. The behavior of doors / trapdoors you can configure in the `doors.yml`.

## Private protection

**Command:** `/lwc -create private [exception]`

**Alias:** `/lwc -c private`, `/lock`, `/cprivate`

**Permission:** `lwc.create.private`

**Desc:** Create a private protection: only you are able to access the block.

With the optional exception you add some protection exception for specific players or groups. [» more infos](#protection-exception)

## Password protection

**Command:** `/lwc -create password <password>`

**Alias:** `/lwc -c password`, `/cpassword`

**Permission:** `lwc.create.password`

**Desc:** Create a password protection: every time you log in you need to unlock the block with `/cunlock` and the password. Anyone who knows the password can access the protection.

## Public protection

**Command:** `/lwc -create public`

**Alias:** `/lwc -c public`, `/cpublic`

**Permission:** `lwc.create.public`

**Desc:** Create a public protection: anyone can use a public protection, but no one can unlock it except for the owner.

## Donation protection

**Command:** `/lwc -create donation [exception]`

**Alias:** `/lwc -c donation`, `/cdonation`

**Permission:** `lwc.create.donation`

**Desc:** Create a donation protection: anyone can put items inside the protection, but they cannot be taken back out.

With the optional exception you add some protection exception for specific players or groups. [» more infos](#protection-exception)

## Display protection

**Command:** `/lwc -create display [exception]`

**Alias:** `/lwc -c display`, `/cdisplay`

**Permission:** `lwc.create.display`

**Desc:** Create a display protection: anyone can view the protection's contents, but cannot modify them.

With the optional exception you add some protection exception for specific players or groups. [» more infos](#protection-exception)

# Modify

**Command:** `/lwc -modify [exception]`

**Alias:** `/lwc -m`, `/cmodify`

**Permission:** `lwc.modify`

**Desc:** Modify an existing protection.

With the optional exception you add some protection exception for specific players or groups. [» more infos](#protection-exception)

# Protection Exception / Access Control List

With some commands you can define various protection exceptions for a block:

- `<playername>`: add a player to the block-whitelist
- `@<player>`: add a player  to the block-whitelist AND give him permissions to manage the exception list of this block (They cannot disable the owner from modifying it.)
- `-<playername>`: remove an already whitelisted player
- `<group>`: add a group to the block-whitelist
- `@<group>`: add a group to the block-whitelist AND give the group the permissions to manage the exception list of this block (They cannot disable the owner from modifying it.)
- `-<group>`: remove an already whitelisted group

You can add more than one user and/or group per command.

**Examples:**

- `/cprivate Hidendra g:moderator` - creates a private protection for yourself, the player "_Hidendra_", and the group "_moderator_"
- `/lwc -c private @pop4959` - creates a private protection for yourself, and the player "_pop4959_", who may also modify the protection
- `/cmodify g:vip Lola123 -Nick123` - modified an exist protection: add the group "_vip_" and the user "_Lola123_" to the whitelist and remove the already defined player "_Nick123_" from the whitelist too.

# Unlock

**Command:** `/lwc -unlock`

**Alias:** `/lwc -u`, `/cunlock`

**Permission:** `lwc.unlock`

**Desc:** Unlock a password-protected block.

# Remove

**Permission:** `lwc.remove`

## Remove Protection

**Command:** `/lwc -remove protection`

**Alias:** `/lwc -r protection`, `/unlock`, `/cremove`

**Desc:** Removes protection from a block no matter the type of protection there had.

## Remove Player Modes

**Command:** `/lwc -remove modes`

**Alias:** `/lwc -r modes`

**Desc:** Removes all player modes from you.

# Admin Commands
- **`/lwc admin view <protection ID>`** - View a protected inventory using the protection's ID, if you're standing beside it.
- **`/lwc admin find <player> [page]`** - Get a list with all protections there are created by a player.
- **`/lwc admin forceowner <new player> [protection ID]`** - Change the owner of a protection.
- **`/lwc admin forceownerall <old player> <new player>`** - Change the owner of all of a player's protections. After these command, maybe you have to restart the server to update the protections.
- **`/lwc admin remove <protection ID>`** - Remove a protection by using the protection ID. [» more infos](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-cleanup#protection-id-remove)
- **`/lwc admin cleanup`** - Attempt to cleanup the database. [» more infos](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-cleanup#cleanup)
- **`/lwc admin expire <time>`** - Delete protections without interaction for a period of time. [» more infos](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-cleanup#expire-delete)
- **`/lwc admin purge <player>`** - Remove all protections by a player. [» more infos](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-cleanup#purge)
- **`/lwc admin version`** - View the loaded LWC version and - if exist - the latest available.
- **`/lwc admin update`** - Update to the latest version of LWC if it's newer than the installed version.
- **`/lwc admin report`** - View the LWC performance / analyse report.
- **`/lwc admin convert`** - Convert another plugin's database to LWC.
- **`/lwc admin clear`** - Either removes all protections or all permissions from the protections.

> **Tipp:** One way to get the ID of a speficically protection is to use the `/lwc admin find <player> [page]` or `/lwc info` command.

# Protection Flags

All about the Protection Flags found [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-Flags).

# Player modes

All about the Player modes found [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Player-modes).

# History

By default, the history is deactivated in the core.yml. You must activate the history to logging new protections and to get result with the history commands:

```yml
    # If true, LWC will not log history about protections. If you are using LWC-Economy and this is disabled, you will
    # NOT receive refunds for purchased protections
    disableHistory: false
```

- **`/lwc history <player>`** - Search the LWC history.
- **`/lwc details <history ID>`** - Display details from "History ID" obtained from `/lwc history`.