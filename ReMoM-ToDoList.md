



[ ] Build button should be locked, even for Settlers when the location is invalid  

[ ] hit Done on the last unit, Next Turn appears, cursor jumps to it  

[ ] Next Turn  
Where does it set the scr for Next_Turn_Proc()?  



*.*MainScreen*  


Task-Level:  

TODO(JimBalcomb,20231107): add the events to the 'Summary Window'  



[ ] Main Screen - Status Window - Gold Reserve  (Total Gold)  
[ ] Main Screen - Status Window - Mana Reserve  (Total Mana)  

[ ] Main Screen - SUmmary Window - Gold Income  
[ ] Main Screen - SUmmary Window - Food Reserve  (Excess Food)  
[ ] Main Screen - SUmmary Window - Mana Income  

[ ] ArmyList Screen - Upkeep - Gold  
[ ] ArmyList Screen - Upkeep - Mana  
[ ] ArmyList Screen - Upkeep - Food  

[ ] Magic Screen - Spell Casting Skill - Base  
[ ] Magic Screen - Spell Casting Skill - Total  
[ ] Magic Screen - Magic Reserve  
[ ] Magic Screen - Power Base  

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

[x] Get_Useable_City_Area()  
[x] City_Map_Square_Is_Shared()  

### Next Turn
[ ] All_City_Calculations()
[ ] Do_City_Calculations()


Do_City_Calculations()  
    |-> CTY_GetFood()  
        |-> CTY_GetTileFood()  
            |-> Get_Useable_City_Area()  
            |-> j_TILE_GetFood()  
                |-> City_Map_Square_Is_Shared()  


[ ] Get_Incomes()    <-| Main_Screen_Draw_Summary_Window()  

_players[] s_WIZARD.gold_reserve  <-| WIZ_GoldIncomes()  
_players[] s_WIZARD.mana_reserve  

_CITIES[] s_CITY.Power        <-| CTY_Recalculate()  
_CITIES[] s_CITY.Research     <-| CTY_Recalculate()  
_CITIES[] s_CITY.Upkeep       <-| CTY_Recalculate()  
_CITIES[] s_CITY.Gold         <-| CTY_Recalculate()  
_CITIES[] s_CITY.Production   <-| CTY_Recalculate()  
_CITIES[] s_CITY.Food         <-| CTY_Recalculate()  




WIZ_TotalUpkeep_Mana()  
CTY_EnchantsUpkeep()  
UNIT_GetManaUpkeep()  
WIZ_GlobalsUpkeep()  


Next_Turn_Proc()  
Next_Turn_Calc()  
j_CTY_RecalculateAll()  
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
j_CTY_RecalculateAll()  


WIZ_GoldIncomes()  
    |-> j_WIZ_GetNUCounts()  
