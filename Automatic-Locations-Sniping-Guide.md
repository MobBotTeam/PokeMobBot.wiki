###Scheduled Intervals
#### Non-GPX
If `UseGPXPathing` is set to `false`,
Sniping will execute every Pokestop.

#### GPX
If `UseGPXPathing` is set to `true` and `GPXFile` is found,
Sniping will execute every second or based on the value in milliseconds for `MinDelayBetweenSnipes` (whichever is higher).

### Description
With this setup, PokeMobBot will rely on a seperate location feeder service called PogoLocationFeeder instead of the config. This service will run on the same machine as PokeMobBot to supply dynamic Pokemon locations from various Discord server channels for sniping.

###Configuration

####PokeFeeder Setup
1. Download the [newest PogoLocationFeeder release](https://github.com/5andr0/PogoLocationFeeder/releases/latest)
 * Download the GUI release
2. Unzip the PokeFeeder release
3. Execute `PogoLocationFeeder.exe`

### PokeMobBot Setup

1. Open PokeMobBot's Config.json
2. Make sure your values are set like below:

    ```JSON
  "SnipeAtPokestops": true,
  "SnipeIgnoreUnknownIv": false,
  "UseTransferIvForSnipe": false,
  "MinPokeballsToSnipe": 20,
  "MinPokeballsWhileSnipe": 5,
  "UseSnipeLocationServer": true,
  "UsePokeSnipersLocationServer": false,
  "SnipeLocationServer": "localhost",
  "SnipeLocationServerPort": 16969,
  "SnipeRequestTimeoutSeconds": 5,
```
3. Run PokeMobBot
4. If you start getting notifications about Pokemon in PogoFeeder GUI, you set it up correctly. In CLI version, no feedback is given currently due to a broken logger. If PokeMobBot attempts to snipe a Pokemon, it may not be able to due to fake locations or the Pokemon despawning.

###NOTE: All PogoLocationFeeder locations are crowd-sourced which means that they are not verified to be true. This means that the majority of locations being fed to PokeMobBot are most likely false.