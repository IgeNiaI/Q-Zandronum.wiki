- Added `sv_weaponstayrefill` flag that allows refilling ammo when `sv_weaponstay` is on. The refill cooldown is hardcoded to be a quarter of weapon respawn time
- Added `cl_weaponsway` cvar that replaces default weapon bobbing with sway

Added following Decorate properties:
| Decorate | Default | Description |
|---|---|---|
| Weapon.AmmoDmScale | 2.5 | In doom when picking up a weapon in deathmatch, it's ammo is multiplied by 2.5. You can now configure that using this property. |
| Weapon.AmmoSpRefill Weapon.AmmoSpRefill1 | 0 | If this value is higher than `0`, then picking up a weapon that the player already has will do one of two things: refill his ammo up to the `Weapon.AmmoGive` value if his ammo is below that; or else give him the amount defined by `Weapon.AmmoSpRefill`. If this property is set to `0`, then the player will always get ammo defined by `Weapon.AmmoGive` property |
| Weapon.AmmoSpRefill2 | 0 | Same as the above, but works for secondary ammo instead or primary |
| Weapon.AmmoDmRefill Weapon.AmmoDmRefill1 Weapon.AmmoDmRefill2 | 0 | Same as three properties above, but works in PvP game modes (Deathmatch, Duels, etc.) instead of PvE (Singleplayer, Coop, etc.) |
| Weapon.SwaySpeed | 1.1 | Configures weapon sway speed and dinstance for players that use `cl_weaponsway` cvar. The value can't be set lower than `1.1`, because that will make the weapon accelerate instead of decelerate. You can still set it to `0` to disable sway completely |
| `+NOPRIMAUTOFIRE` and `+NOALTAUTOFIRE` |  | Same as `+NOAUTOFIRE`, but only affect primary or secondary fire respectively |
| `+SEEKERMISSILENOZ` |  | Same as SEEKERMISSILE, but doesn't follow the target along Z axis |
| `+NOEXPLODECEILING` |  | When hitting the ceiling the projectile just stops instead of exploding |
| `+FPF_NOAUTOAIM` |  | Backported from GZDoom, disables autoaim for this attack |
| `+XF_QROCKETJUMP` |  | Exploded missiles will thrust the player like in Quake games |
| `+FBF_QUAKETHRUST` |  | A flag to be used with `A_FireBullets` function. It makes the thrust to consider player's pitch, and thus allows pushing enemies vertically |