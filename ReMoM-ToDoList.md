


## Short-List
    Main Screen - Summary Window - Gold Income  
    Main Screen - Summary Window - Mana Income  
    ArmyList Screen - Upkeep - Food
    ArmyList Screen - Upkeep - Mana  




[ ] Build button should be locked, even for Settlers when the location is invalid  

[ ] hit Done on the last unit, Next Turn appears, cursor jumps to it  

[ ] Next Turn  
Where does it set the scr for Next_Turn_Proc()?  



*.*MainScreen*  


Task-Level:  

TODO(JimBalcomb,20231107): add the events to the 'Summary Window'  



[x] Main Screen - Status Window - Gold Reserve  (Total Gold)  
[x] Main Screen - Status Window - Mana Reserve  (Total Mana)  

[ ] Main Screen - Summary Window - Gold Income  
[x] Main Screen - Summary Window - Food Reserve  (Excess Food)  
[ ] Main Screen - Summary Window - Mana Income  

[x] ArmyList Screen - Upkeep - Gold  
[ ] ArmyList Screen - Upkeep - Mana  
[ ] ArmyList Screen - Upkeep - Food  

[x] Magic Screen - Spell Casting Skill - Base  
[x] Magic Screen - Spell Casting Skill - Total  
[x] Magic Screen - Magic Reserve  
[x] Magic Screen - Power Base  

[ ] Magic Screen - Power Distribution - Mana  
[ ] Magic Screen - Power Distribution - Research  
[ ] Magic Screen - Power Distribution - Skill  

[ ] City Screen - Resources - Food - Harvested  
[ ] City Screen - Resources - Food - Eaten  
[ ] City Screen - Resources - Food - Leftovers  
[ ] City Screen - Resources - Production  
[ ] City Screen - Resources - Gold - Total  
[ ] City Screen - Resources - Gold - Upkeep  
[ ] City Screen - Resources - Gold - Income  
[ ] City Screen - Resources - Magical Power  
[ ] City Screen - Resources - Spell Research  



### Calculations

### Calculations - Resources

### Calculations - Resources

### Calculations - Resources - Food

### Calculations - Resources - Mana

Magic Screen  
Nominal Casting Skill  
    Player_Base_Casting_Skill() + Player_Hero_Casting_Skill()  
Base Casting Skill  
    Player_Base_Casting_Skill()

[x] Player_Base_Casting_Skill()  
[x] Player_Hero_Casting_Skill()  



### Next Turn
[ ] All_City_Calculations()  
[ ] Do_City_Calculations()  
[x] City_Food_Production()  
[x] City_Production_Production()  
[x] City_Gold_Production()  
[x] City_Gold_Mainanence()  
[x] City_Research_Production()  
[x] City_Mana_Production()  

[x] Terrain_Is_River()  
[x] Terrain_Is_Sailable()  
[x] City_Map_Square_Is_Shared()  
[x] Get_Useable_City_Area()  

[x] City_Food_Terrain()  
[x] City_Food_WildGame()  
[x] Map_Square_Food2()  

[x] City_Rebel_Count()  
[x] Map_Square_Production_Bonus()  

[x] Map_Square_Gold_Bonus()  
[x] City_Road_Trade_Bonus()  
[x] Map_Square_Gold_Income()  

[x] Map_Square_Magic_Power()  

[x] Update_Players_Gold_Reserve()  
[x] Players_Update_Magic_Power()  
[x] Players_Apply_Magic_Power()  
[ ] WIZ_ResearchProgress()  
[ ] WIZ_ProcessUpkeep()  
[ ] CTY_OutpostGrowth()  
[ ] CTY_ProgressTurn()  
[ ] CTY_CountNightshades()  

[x] Players_Normal_Units()  

[ ] Get_Power_Incomes()  
[ ] Get_Power_Incomes_Base()  
[ ] Get_Research_Bonus()  



_players[] s_WIZARD.gold_reserve  
_players[] s_WIZARD.mana_reserve  

```
Next_Turn_Proc()  
    |-> Next_Turn_Calc()  
        |-> All_City_Calculations()  

        |-> Update_Players_Gold_Reserve()  
            |-> Players_Normal_Units()  

        |-> Players_Update_Magic_Power()  

        |-> Players_Apply_Magic_Power()  
            |-> Get_Power_Incomes()  
                |-> Get_Power_Incomes_Base()  
                |-> Get_Research_Bonus()  

        |-> WIZ_ResearchProgress()  

        |-> WIZ_ProcessUpkeep()  

        |-> CTY_OutpostGrowth()  

        |-> CTY_ProgressTurn()  

        |-> CTY_CountNightshades()  

```



_CITIES[] s_CITY.food_units  
_CITIES[] s_CITY.production_units  
_CITIES[] s_CITY.gold_units  
_CITIES[] s_CITY.building_maintenance  
_CITIES[] s_CITY.research_units  
_CITIES[] s_CITY.mana_units  
```
Do_City_Calculations()  
    |-> City_Food_Production()  
        |-> City_Food_Terrain()  
            |-> Get_Useable_City_Area()  
            |-> Map_Square_Food2()  
                |-> City_Map_Square_Is_Shared()  
        |-> City_Food_WildGame()  
    |-> City_Production_Production()  
        |-> City_Rebel_Count()  
        |-> Map_Square_Production_Bonus()  
    |-> City_Gold_Production()  
        |-> Get_Useable_City_Area()  
        |-> Map_Square_Gold_Bonus()
            |-> Terrain_Is_River()  
            |-> Terrain_Is_Sailable()  
        |-> City_Road_Trade_Bonus()  
            |-> Test_Bit_Field()  
        |-> City_Rebel_Count()  
        |-> City_Rebel_Count()  
        |-> Map_Square_Gold_Income()  
            |-> City_Map_Square_Is_Shared()  
    |-> City_Gold_Mainanence()  
    |-> City_Research_Production()  
    |-> City_Mana_Production()  
        |-> Get_Useable_City_Area()  
        |-> Map_Square_Magic_Power()  
            |-> City_Map_Square_Is_Shared()  
```


[ ] Get_Incomes()    <-| Main_Screen_Draw_Summary_Window()  

_players[] s_WIZARD.gold_reserve  <-| WIZ_GoldIncomes()  
_players[] s_WIZARD.mana_reserve  

_CITIES[] s_CITY.Power        <-| Do_City_Calculations()  
_CITIES[] s_CITY.Research     <-| Do_City_Calculations()  
_CITIES[] s_CITY.Upkeep       <-| Do_City_Calculations()  
_CITIES[] s_CITY.Gold         <-| Do_City_Calculations()  
_CITIES[] s_CITY.Production   <-| Do_City_Calculations()  
_CITIES[] s_CITY.Food         <-| Do_City_Calculations()  




WIZ_TotalUpkeep_Mana()  
CTY_EnchantsUpkeep()  
UNIT_GetManaUpkeep()  
WIZ_GlobalsUpkeep()  


Next_Turn_Proc()  
Next_Turn_Calc()  
All_City_Calculations()  
j_WIZ_GoldIncomes()  
j_WIZ_SetPowerBases()  
j_WIZ_PowerIncomes()  
j_WIZ_ResearchProgress()  
j_WIZ_ProcessUpkeep()  
j_CTY_OutpostGrowth()  
j_CTY_ProgressTurn()  
j_WIZ_ProcessGlobals()  
...  
j_WIZ_RecordHistory()  
...  
All_City_Calculations()  


WIZ_GoldIncomes()  
    |-> j_WIZ_GetNUCounts()  
