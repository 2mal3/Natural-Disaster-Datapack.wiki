### This article will be updated soon. Currently the information is not up to date.
***
With the API of the Natural Disasters Datapack you can determine how often natural disasters occur, and how long they last.
First you need to create the following functions tags:
* `ndd_api:new_time` to modify the time between natural disasters
* `ndd_api:thunderstorm_time` to modify the time of the thunderstorm
* `ndd_api:doline_time` to modify the time of the doline
* `ndd_api:hail_time` to modify the time of the hail
* `ndd_api:drought_time` to modify the time of the drought
* `ndd_api:firestorm_time` to modify the time of the firestorm
* `ndd_api:acid_rain_time` to modify the time of the acid rain
* `ndd_api:hurricane_time` to modify the time of the hurricane
* `ndd_api:blizzard_time` to modify the time of the blizzard
* `ndd_api:sandstorm_time` to modify the time of the sandstorm

In these functions tags you can write your functions that are used to change the times.                           
To change the time you can change the ndd.time of ndd.data. The normal value stored in the Config is always assumed. Where 0 is the end of the natural disaster.                                        

Example: This command is in a function executed by ndd_api:thunderstorm_time.                                     
`scoreboard players set ndd.time ndd.data 10`                                                                    
This command sets the time until the storm stops to 10 or actually 15 seconds (from 150).
