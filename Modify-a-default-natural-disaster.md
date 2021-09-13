After each start of a default natural disaster, you can change its duration and run custom scripts that further modify the natural disaster.
Each natural disaster after its execution calls its corresponding function tag, in which you can write your modifications.
* Acid rain: `2mal3:nadi/api/natural_disasters/acid_rain`
* Blizzard: `2mal3:nadi/api/natural_disasters/blizzard`
* Doline: `2mal3:nadi/api/natural_disasters/doline`
* Drought: `2mal3:nadi/api/natural_disasters/drought`
* Firestorm: `2mal3:nadi/api/natural_disasters/firestorm`
* Hail: `2mal3:nadi/api/natural_disasters/hail`
* Hurricane: `2mal3:nadi/api/natural_disasters/hurricane`
* Meteoroid: `2mal3:nadi/api/natural_disasters/meteoroid`
* Sandstorm: `2mal3:nadi/api/natural_disasters/sandstorm`
* Thunderstorm: `2mal3:nadi/api/natural_disasters/thunderstorm`
* Zombie Apocalypse: `2mal3:nadi/api/natural_disasters/zombie_apocalypse`

To change the time of the natural disaster in your function, you only need to change the score %time in nadi.data (specified in minutes).
