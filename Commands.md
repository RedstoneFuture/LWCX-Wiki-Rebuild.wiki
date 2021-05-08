With the **/core.yml** you can add custom blocks to enable the manual block protection via commands. Additionally, it's possible to activate the "**autoRegister**" to protect the blocks with placing.

All blocks you can protect with different types with various behaviors for other people there want to interact with it:
- private: `/cprivate` [» more infos](#private-protection)
- public: `/cpublic` [» more infos](#public-protection)
- password protection: `/cpassword` [» more infos](#password-protection)
- open for donation: `/cdonation` [» more infos](#donation-protection)
- only to display the input: `/cdisplay` [» more infos](#display-protection)

# INFO

**Command:** `/lwc -info`

**Alias:** `/lwc -i`, `/lwci`

**Desc:** Punch a protection to view information on it. For some block details you need access to the block.

# REMOVE

**Command:** `/lwc -remove protection`

**Alias:** `/lwc -r protection`, `/unlock`, `/cremove`

**Desc:** Removes protection from a block no matter the type of protection there had.

# CREATE a protection

## PRIVATE protection

**Command:** `/lwc -create private [exception]`

**Alias:** `/lwc -c private`, `/lock`, `/cprivate`

**Desc:** Create a private protection: only you are able to access the block.

With the optional exception you add some protection exception for spefific players or groups. [» more infos](#protection-exception)

## PUBLIC protection

**Command:** `/lwc -create public`

**Alias:** `/lwc -c public`, `/cpublic`

**Desc:** Create a public protection: anyone can use a public protection, but no one can unlock it except for the owner.

## PASSWORD protection

**Command:** `/lwc -create password <password>`

**Alias:** `/lwc -c password`, `/cpassword`

**Desc:** Create a password protection: every time you log in you need to unlock the block with `/cunlock` and the password. Anyone who knows the password can access the protection.

## DONATION protection

**Command:** `/lwc -create donation [exception]`

**Alias:** `/lwc -c donation`, `/cdonation`

**Desc:** Create a donation protection: anyone can put items inside the protection, but they cannot be taken back out.

With the optional exception you add some protection exception for spefific players or groups. [» more infos](#protection-exception)

## DISPLAY protection

**Command:** `/lwc -create display [exception]`

**Alias:** `/lwc -c display`, `/cdisplay`

**Desc:** Create a display protection: anyone can view the protection's contents, but cannot modify them.

With the optional exception you add some protection exception for spefific players or groups. [» more infos](#protection-exception)

# PROTECTION EXCEPTION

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
