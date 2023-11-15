


## Food Per Farmer
```
City_Food_Production()
    if Halfling or Animist's Guild
        food_units = farmer_count * 3
    else
        food_units = farmer_count * 2
```
## Production Per Worker
```
City_Production_Production()
    if Dwarf or Klackon
        production2_per_worker = 6
    else
        production2_per_worker = 4
```
## Road Trade Bonus
```
City_Road_Trade_Bonus()
    if connected
        if src race != dst race
            road trade bonus = dst population
        else
            road trade bonus = dst population / 2
    max road trade bonus = src population * 3
```
