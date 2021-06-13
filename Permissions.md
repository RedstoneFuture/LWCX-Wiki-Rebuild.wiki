> **Note:** All modern permission plugins support wildcard permissions. Some wildcard permissions are defined in the [plugin.yml](https://github.com/pop4959/LWCX/blob/master/src/plugin.yml) manually, so if you have permission priorisation problems wth grouped or whildcard permissions, check this file at first to validate the prio based of child permission and the default value.

# Basic Permissions

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Commands)

| Node | Description | Default
|:---|:---|:---|
| protection info | `lwc.info` | false |
| modify | `lwc.modify` | false |
| unlock | `lwc.unlock` | false |
| remove | `lwc.remove` | false |

## Create a protection

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Commands#create-a-protection)

| Node | Description | Default
|:---|:---|:---|
| Private protection | `lwc.create.private` | false |
| Public protection | `lwc.create.public` | false |
| Password protection | `lwc.create.password` | false |
| Donation protection | `lwc.create.donation` | false |
| Display protection | `lwc.create.display` | false |

## Autoprotect

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Configuration#blocks)

**`lwc.autoprotect`:** Gives you access to creating automatic protections. (Default: `false`)

## Protection Flags

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Protection-Flags)

| Node | Description | Default
|:---|:---|:---|
| Magnet flag | `lwc.flag.magnet` | false |
| Redstone flag | `lwc.flag.redstone` | false |
| Auto Close flag | `lwc.flag.autoclose` | false |
| Allow Explosions flag | `lwc.flag.allowexplosions` | false |
| Hopper, Hopperin and Hopperout flag | `lwc.flag.hopper` | false |
| Exemption flag | `lwc.flag.exemption` | false |

**`lwc.allflags`:** Gives you access to every usable flag. (Default: `false`)

## Basic Permission Pack

**`lwc.protect`:** The main permission node that is given to players by default. **(Default: `true`)**

It allows players to:

 - `lwc.info`
 - `lwc.modify`
 - `lwc.unlock`
 - `lwc.remove`
 - `lwc.create.∗`
 - `lwc.autoprotect`
 - `lwc.flag.∗`

# Access Deny

**`lwc.deny`:** Denys you access to any block LWC can protect based your [block configuration](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Configuration#blocks). (Default: `false`)

For example, with this permission set, you cannot open even unprotected chests (if protectable).

# Player modes

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Player-modes)

| Node | Description | Default
|:---|:---|:---|
| Persist mode | `lwc.mode.persist` | false |
| Nolock mode | `lwc.mode.nolock` | false |
| Nospam mode | `lwc.mode.nospam` | false |
| Droptransfer mode | `lwc.mode.droptransfer` | false |

**`lwc.allmodes`:** Gives you access to every usable mode, provided they are already disabled in the `core.yml`. (Default: `false`)

# Staff permissions

| Node | Description | Default
|:---|:---|:---|
| open anyone's protection but not remove them | `lwc.mod` | false |
| shows protection notices ¹ | `lwc.shownotices` | op |

¹ For example, when they click on a protection they can access, they will see `Notice: This XXXX is protected by YYY`. This is mainly useful for administrative roles so that you know that a chest you opened is protected by LWC and who it is protected by.