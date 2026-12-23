# How to give permissions

By default, admin commands in our scripts require **god** permission in QBCore and **admin** permission in ESX.

You can change the required permissions in `framework/sv-functions.lua`, in `Functions.Server.IsAdmin()`.

To give someone access, add them to the right group in `server.cfg`:

```
add_principal identifier.fivem:XXXXXXX group.god
add_principal identifier.fivem:XXXXXXX group.admin
```

Then restart your server.

{% hint style="danger" %}
**ESX only:** if it still doesn't work, run `/setgroup [id] admin` in game.
{% endhint %}
