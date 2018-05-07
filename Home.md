Welcome to the LLU-timekeeper wiki!

The Goal is to try to get the difference between Sum Hrs and Create a new Task: Break/Fix Standby and use that to reconcile the difference. 

 See Image attached as reference:  ![](https://imgur.com/a/0tTS3Pc)
 https://imgur.com/a/0tTS3Pc 



Ideally it should be something simple like 
$oIE = _IECreate ("URL")

$VarTotalHRsReq = 8

$VarSumHrsMon = IE Object Name for the bottom row on the Monday Column ![](https://imgur.com/sRJ485a)
https://imgur.com/sRJ485a

$VarBreakFixMon = IE Object Name for the Break/Fix standby row for Monday column ![](https://imgur.com/INwwNIN) https://imgur.com/INwwNIN And ![](https://imgur.com/mzzLR9v)https://imgur.com/mzzLR9v

**$VarReconcile = SetIEObjectTagName($oIE, "($VarTotalHRsReq - $VarBreakFixSun)")**

this is where I get stuck since I am currently unable to get the IEObjectTagID/Name of those Span variables that need to be edited in the table linked above.



