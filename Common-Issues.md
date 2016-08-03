#Known Issues for PokeMobBot v1.1.3
## Issue
Console displays multiple "504: Bad Gateway" errors when `UsePokeSnipersLocationServer` is set to `true`
#### Workaround
Set `UsePokeSnipersLocationServer` to `false`and set `usePokeSnipers` to `true` in PoGoLocationFeeder if using that service.
Read the [Sniping guide](https://github.com/PocketMobsters/PokeMobBot/wiki/Automatic-Locations-Sniping-Guide) for more information about PogoLocationFeeder.

## Issue
Console displays multiple "NullReferenceExceptions" referencing the SnipePokemonTask function when `SnipeAtPokestops` is set to `true` and `UseSnipeLocationServer` is set to `false`.
#### Workaround
Manual sniping is not currently working right now in 1.1.3. 
