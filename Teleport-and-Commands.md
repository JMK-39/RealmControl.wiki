**English** | [简体中文](传送授权与命令)

# Teleport authorization and commands

The teleport module changes vanilla `/tp` and `/teleport`. **FREE** mode permits unrestricted player use; **AUTHORIZED** mode requires remaining uses or an unexpired timed grant. A master switch disables the modification. Authorized players subject to these limits can teleport themselves, not other entities.

Admin bypass normally exempts permission level 2+. If disabled, level 2 also needs authorization; levels 3 and 4 still bypass. A custom denial message supports `&` colors and `{player}`.

| Command | Purpose / access |
| --- | --- |
| `/kt world help` | Structure-command help |
| `/kt world structure` | Inspect structures at the player's position |
| `/kt world list-structures` | List registered structures; level 2 |
| `/kt tpd` | Check your own teleport authorization |
| `/kt tpd help` | Teleport-authorization help |
| `/kt tpd allow count <players> <amount>` | Add teleport uses; level 2 |
| `/kt tpd allow time <players> <seconds>` | Add timed authorization; level 2 |
| `/kt tpd check <player>` | Inspect another player's authorization; level 2 |
| `/kt tpd clear <players>` | Clear both uses and timed authorization; level 2 |
| `/kt reload` | Reload registered module configuration; level 2 |

For example, `/kt tpd allow count Alex 3` adds three uses, and `/kt tpd allow time Alex 300` grants five minutes. Counts are added to existing uses; time extends the current expiry if it has not expired. Timed grants use elapsed real time.
