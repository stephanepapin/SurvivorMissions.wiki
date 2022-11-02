Welcome to the SurvivorMissions wiki!

# Installation de base
1. Récupérer le mod, l'installer sur le serveur et le configurer suivant la procédure de base du mod sur le workshop ou sur la page d'acceuil
2. Dans le init.c<br>
ajouter <br> 
`// Missions radio correctif` <br>
`EventsWorldData.TerritoryCheck();`

dans la section `Void Main()`

Modifier les fichiers selon la procédure décrite : https://discord.com/channels/657665723484733450/870624164380291082

> Hey y'all!  So with the generous help of Funkdoc, I was able to script a check for BaseBuildingBase so that Missions no longer spawn if someones base is built within the specified radius (in this case, 120m, twice my servers set territory radius)!  Tested on Vanilla and Expansion base pieces (BBP is untested).  All you have to do is add this line <br>

`static ref array<vector> TerritoryBldChk = new array<vector>; `<br>
 to the TOP of your EventsWorldData.c  file,  just above: <br>
`void EventsWorldData()`
`{`
`Also in EventsWorldData(), add the following function:`
`I placed mine just after `
`static bool GetBuildingsAtLoc`
`{`
  `and before `
`static void CheckEWD()`
`{`
 
`Function to be added: `
    `static void TerritoryCheck()`
    `{`
        `Print("[SEM] EWD Territory Check Start!" );`
        `int TerrCount = 0;`
        `int SecCount = 0;`
        `int NumMisPos = MissionPositions.Count();`
        `Print("[SEM] EWD Territory Check :: "+ NumMisPos +" missions to be checked!" );`
        
        `string Description[4];`
        `string EventName;`
        `string Type;`
        `string Secondary;`
        `bool IsInTerritory;`
        
        `for ( int p=0; p < MissionPositions.Count(); p++ )`
        `{`
            `IsInTerritory = false;`
            `TerritoryBldChk.Clear();`
            `EventName = MissionEvents.Get(p);`
            `EventName.ParseString( Description );`
            `Type = Description[0];`
            `Secondary = Description[3];`
            `Object FoundObject;`
            `string ObjectType;`
            
            `if ( SecondaryMissionCHK( Type, Secondary, -1) )`
            `{`
                `for ( int xy=0; xy < TerritoryBldChk.Count(); xy++)`
                `{`
                    `GetGame().GetObjectsAtPosition( TerritoryBldChk.Get(xy), 120.0, ObjectList, ObjectCargoList );`
                    `for ( int o=0; o < ObjectList.Count(); o++)`
                    `{`
                        `FoundObject = ObjectList.Get(o);`
                        `ObjectType = FoundObject.ToString();`
                        `if ( GetGame().ObjectIsKindOf( FoundObject, "BaseBuildingBase" ))`
                        `{`
                            `IsInTerritory = true;`
                            `SecCount++;`
                            `Print("[SEM] Territory Check :: Mission: ("+ MissionEvents.Get(p) +"), 2nd part is too close to a players territory, removing it from the mission list.");`
                            `break;`
                        `}`
                    `}`
                    `if ( IsInTerritory ) break;`
                `}`
            `}`
 
            `//Check primary mission`
            `if ( !IsInTerritory )`
            `{`
                `GetGame().GetObjectsAtPosition( MissionPositions.Get(p), 120.0, ObjectList, ObjectCargoList );`
                `for ( int n=0; n < ObjectList.Count(); n++)`
                `{`
                    `FoundObject = ObjectList.Get(n);`
                    `ObjectType = FoundObject.ToString();`
                    `if ( GetGame().ObjectIsKindOf( FoundObject, "BaseBuildingBase" ))`
                    `{`
                        `IsInTerritory = true;`
                        `TerrCount++;`
                        `Print("[SEM] Territory Check :: Mission: ("+ MissionEvents.Get(p) +"), is too close to a players territory, removing it from the mission list.");`
                        `break;`
                    `}`
                `}`
            `}`
            `//Remove mission from pool in case...`
            `if ( IsInTerritory )`
            `{`
                `MissionPositions.RemoveOrdered(p);`
                `MissionEvents.RemoveOrdered(p);`
                `p--;                `
            `}`
        `}`
        `Print("[SEM] EWD Territory Check Summary :: "+ NumMisPos +" missions have been checked, Valid Mission Positions/Events remaining: "+ MissionPositions.Count() );`
        `if ( TerrCount == 0 && SecCount == 0 ) Print("[SEM] EWD Territory Check...OK");`
        `if ( TerrCount > 0 ) Print("[SEM] EWD Territory Check Summary: "+ TerrCount +" primary mission zones have territories too close and have been removed from the pool!");`
        `if ( SecCount > 0 ) Print("[SEM] EWD Territory Check Summary: "+ SecCount +" scecondary mission zones have territories too close and have been removed from the pool!");`
    `}`
***
Then down in 
static bool SecondaryMissionCHK
 add 
`            if ( nr == -1 )`
            `{`
                `for ( int d=0; d < ExtendedPosList.Count(); d++) `
                `TerritoryBldChk.Insert( ExtendedPosList.Get(d) );`

                `return ExtendedPosList.Count() > 0;`
            `}`
 just below 
`        if ( GetBuildingsAtLoc( building, location, ExtendedPosList ))`
        `{`
Then add this line to  the very end of your "void Main()" in init.c like so: 
`    EventsWorldData.TerritoryCheck();`
`}`
Also, the 60.0 in the function above is the search radius.  If using Expansion Territories, I suggest you match your territory radius setting here.

This will kick out a log in your script file as well.  Here is an example of the results in the script log for my Chernarus server:  
SCRIPT       : [SEM] EWD Territory Check Summary :: 897 missions have been checked, Valid Mission Positions/Events remaining: 743
SCRIPT       : [SEM] EWD Territory Check Summary: 113 primary mission zones have territories too close and have been removed from the pool!
SCRIPT       : [SEM] EWD Territory Check Summary: 41 scecondary mission zones have territories too close and have been removed from the pool!
SCRIPT       : [SMM] 743 SurvivorEvents successfully cached from EventsWorldData.
