customsupercheck --function to allow another mod to pass its own super prereq check for if a romhack wants to set a specific super requirement
supermoveset--function to store super toggles for other mods with the functions having false for off and true for this mod to toggle which allows other mods such as movesets to act differently when super

getringcount --this function allows other mods to check ringcount

increaseringcount --this function allows other mods to modify ringcount

getversion --this function returns the sonic health version

addallycheck --expects the function to have parameters customfunc(attacker,victim) param victim mariostate of the player being attacked and param attacker mariostate of the player attacking and the function should return 1 (when the hit player is an ally and you don't want the player to affect their ally),return 2 (when the hit player is an ally and you want the interaction to happen without ring loss), and return 0 otherwise(which causes the hit player to lose rings on hit).

get_serversetting -- function that returns the value of a gGlobalSyncTable variable or variables used by sonichealth mod

getshield --this function allows other mods to check the player's shield

giveshield ----this function allows other mods to give/take away a shield

addcustomenemyfunction --this function allows other mods to have custom interactions

isplayersuper --this function returns whether a player is super

deprecated addsuperenemyfunction--this function allows other mod's objects to have unique interactions with super forms use addcustomenemyfunction instead