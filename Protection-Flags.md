LWC has multiple protection flags which enhance similar block protections in very specific ways. You get the flag values of a block with the command `/cinfo`.

# Magnet

- **Command:** `/lwc flag magnet <"true" or "false">` or `/cmagnet <"true" or "false">`

- **Permission:** `lwc.flag.magnet`

# Redstone

By default this flag will disable redstone mechanics on the protections. The default behavior you can configurate in the `core.yml`:

```yml
protections:
    denyRedstone: true
```

The redstone flag either disables or enables redstone use on the protection.

- **Command:** `/lwc flag redstone <"true" or "false">` or `/credstone <"true" or "false">`

- **Permission:** `lwc.flag.redstone`

# Autoclose

- **Command:** `/lwc flag autoclose <"true" or "false">` or `/cautoclose <"true" or "false">`

- **Permission:** `lwc.flag.autoclose`

# Allowexplosions

By default, protected block get also destroy with explosions. With this flag you can prevent or allow the block destruction at explosions.

- **Command:** `/lwc flag allowexplosions <"true" or "false">` or `/callowexplosions <"true" or "false">`

- **Permission:** `lwc.flag.allowexplosions`

![Allowexplosions_Flag](https://user-images.githubusercontent.com/4140635/123526623-71c64a80-d6d9-11eb-8191-55f6ae2b7e18.gif)

# Hopper flags

- **Permission:** `lwc.flag.hopper`

## Hopper

By default, hoppers can not interact with protections to prevent griefing. The default behavior you can configurate in the `core.yml`:

```yml
protections:
    denyHoppers: true
```

This flag sets the hopper behavior when they're built to **insert / extract items** from protected inventory blocks, such as chests.

> **Note:** The "Hopperin" and "Hopperout" flag are childrends of the "Hopper" flag. Activate the behavior with a activation by one of them. Deactivate the behavior with a deactivation of the "Hopper" AND the "Hopperin" / "Hopperout" flag.

- **Command:** `/lwc flag hopper <"true" or "false">` or `/chopper <"true" or "false">`

## Hopperin

This flag sets the hopper behavior when they're built to **insert items** from protected inventory blocks, such as chests.

> **Note:** This flag is a child of the "Hopper" flag. Activate the behavior with a activation by one of them. Deactivate the behavior with a deactivation of the "Hopper" AND the "Hopperin" flag.

- **Command:** `/lwc flag hopperin <"true" or "false">` or `/chopperin <"true" or "false">`

![Hopperin_Flag](https://user-images.githubusercontent.com/4140635/123524948-cb287c80-d6cd-11eb-981b-0407d7130da0.gif)

## Hopperout

This flag sets the hopper behavior when they're built to **extract items** from protected inventory blocks, such as chests.

> **Note:** This flag is a child of the "Hopper" flag. Activate the behavior with a activation by one of them. Deactivate the behavior with a deactivation of the "Hopper" AND the "Hopperout" flag.

- **Command:** `/lwc flag hopperout <"true" or "false">` or `/chopperout <"true" or "false">`

![Hopperout_Flag](https://user-images.githubusercontent.com/4140635/123524531-3cb2fb80-d6cb-11eb-840a-c47207906097.gif)

# Exemption

- **Permission:** `lwc.flag.exemption`