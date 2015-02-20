[ FORMAT -1: VTS DATA ]
(data is coming from VTS devices)

Example : File name : 862170011627815.xml																							
FULL DATA FORMAT : 																							
<t1>																							
<x a="NORMAL" b="v1.45C" c="1" d="26.25148N" e="79.86157E" f="0.06" g="2015-01-29 00:00:09" h="2015-01-29 00:00:08" i="2" j="5" k="3" l="5" m="6" n="6" o="3" p="5" q="0" r="12.88"/>																						
……...																							
</t1>																					
DESCRIPTION :																							
<t1> = Root node opening, </t1> closing																							
a = Message Type																							
b= Version																							
c =Fix																							
d = Latitude																							
e = Longitude																							
f = Speed																							
g = Server Time																							
h = Device Time																							
i to p = IO’s (configurable)																							
q = Signal Strength																							
r = Supply Voltage 																														
LAST DATA FORMAT :																							
<t1>																							
<x a="NORMAL" b="v1.53T" c="1" d="27.35942N" e="82.06958E" f="1.0" g="2015-01-29 18:53:39" h="2015-01-29 18:53:38" i="2219" j="2123" k="2093" l="2088" m="2328" n="2097" o="1960" p="809120058" q="0" r="8.97" s="57.86" t="2015-01-29 17:23:04" u="2015-01-29 18:47:02"/>																							
</t1>																																			
DESCRIPTION :																							
a = Message Type																							
b= Version																							
c =Fix																							
d = Latitude																							
e = Longitude																							
f = Speed																							
g = Server Time																							
h = Device Time																							
i to p = IO’s (configurable)																							
q = Signal Strength																							
r = Supply Voltage 																							
s= Day Max Speed																																				
t= Day Max Speed Time																																	
u = Last Halt Time														

[ FORMAT -2: PERSON TRACKER DATA]
(NOTE: In this case data is not coming from VTS devices but from mobile application)

FULL DATA FORMAT :PERSON TRACKER
<x a="5" b="ver4.3-(GPS-OFF)(airtel-BL-:-34)" c="1" d="0.0" e="0.0" f="-" g="2015-01-01 10:04:38" h="2015-01-01 00:09:35" ab="405,54,302396,0"/>
																				
DESCRIPTION :
								
a = Message Type																							
b= Version																							
c =Fix																							
d = Latitude																							
e = Longitude																							
f = Speed (NA)																							
g = Server Time																							
h = Device Time																							
ab = cell id																							
									
LAST DATA FORMAT :PERSON TRACKER

<x a="5" b="ver5.3(24HR)-(GPS-OFF)(Airtel-BL-:-89-NA-API:16)" c="1" d="0.0" e="0.0" f="-" g="2015-02-11 19:04:17" h="2015-02-11 19:03:46" ab="405,54,2913,0"/>
													
DESCRIPTION:																						
a = Message Type																							
b= Version																							
c =Fix																							
d = Latitude																							
e = Longitude																							
f = Speed (NA)																							
g = Server Time																							
h = Device Time																							
ab = cell id