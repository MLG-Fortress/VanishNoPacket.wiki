## VanishNoPacket

A Bukkit plugin using Spout

Hide from players!

## Commands
    /vanish
This command will toggle your visibility on the server

## Installation

0. Install Spout.
1. Put vanish.jar inside your plugins directory.
2. Give permissions to users.
3. Start server and go! There is no configuration necessary (or possible).


## Permissions

    vanish.standard
Gives a user vanish.vanish, vanish.see, vanish.nopickup and vanish.nofollow.

---
If you want to customize a player's permissions more, then use the below permissions instead.

    vanish.vanish
Allows a user to use /vanish and toggle their visibility. 

    vanish.see
Allows a user to see invisible users. You'll want to give this to anyone with vanish.vanish.

    vanish.nopickup
If true, user will not pick up items when invisible. Good for hiding your presence.

    vanish.nofollow
If true, mobs will not start following the user when invisible. Good for hiding your presence.

An example permissions config, using PermissionsBukkit

    users:
        mbaxter:
            permissions:
                vanish.standard: true
Obviously you can also give permissions to groups. 