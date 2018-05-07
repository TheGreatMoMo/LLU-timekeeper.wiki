Welcome to the LLU-timekeeper wiki!

The Goal is to try to get the difference between Sum Hrs and Create a new Task: Break/Fix Standby and use that to reconcile the difference. 

See Image attached as reference:![](https://imgur.com/a/0tTS3Pc)
<blockquote class="imgur-embed-pub" lang="en" data-id="a/0tTS3Pc"><a href="//imgur.com/0tTS3Pc"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>


Ideally it should be something simple like 
$oIE = _IECreate ("URL")
$VarTotalHRsReq = 8
$VarSumHrsSun = IE Obect Name for the bottom row on the Sunday Column
$VarBreakFixSun = IE Object Name for the Break/Fix standby row for sunday column
**$VarReconcile = SetIEObjectTagName($oIE, "($VarTotalHRsReq - $VarBreakFixSun)")**

this is where i get stuck since I am currently unable to get the IEObjectTagID/Name of those Span variables that need to be edited in the table linked above.



