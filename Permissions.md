> **Note:** All permissions and permission are define in the [plugin.yml](https://github.com/pop4959/LWCX/blob/master/src/plugin.yml) of LWCX.

> **WARN:** All modern permission plugins support wildcard permissions. Some wildcard permissions are defined in the [plugin.yml](https://github.com/pop4959/LWCX/blob/master/src/plugin.yml) manually, so if you have permission priorisation problems wth grouped or whildcard permissions, check this file at first to validate the prio based of child permission and the default value.

# Basic Commands

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Commands)

| Node | Description | Default
|:---|:---|:---|
| protection info | `lwc.info` | false |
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

# Autoprotect

**`lwc.autoprotect`:** Gives you access to creating automatic protections. (Default: `false`)

This is provided they are set to auto register in the `core.yml`.

**Example:** If a user place a `chest` and have the permission for autoprotect, it will instantly protect as "private".

```yml
    blocks:
        CHEST:
            enabled: true
            autoRegister: private
```

# Protection Flags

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

# Player modes

**Full tutorial:** [here](/RedstoneFuture/LWCX-Wiki-Rebuild/wiki/Player-modes)

| Node | Description | Default
|:---|:---|:---|
| Persist mode | `lwc.mode.persist` | false |
| Nolock mode | `lwc.mode.nolock` | false |
| Nospam mode | `lwc.mode.nospam` | false |
| Droptransfer mode | `lwc.mode.droptransfer` | false |

**`lwc.allmodes`:** Gives you access to every usable mode, provided they are already disabled in the `core.yml`. (Default: `false`)