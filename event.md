
# `cgi-bin/event.pl` documentation

[Sun elevation](https://github.com/FrankThomasTveter/astro-api/wiki/event#600---detect-local-diurnal-sun-rise),
[Moon elevation](https://github.com/FrankThomasTveter/astro-api/wiki/event#800---detect-local-diurnal-moon-rise),
[Twilight](https://github.com/FrankThomasTveter/astro-api/wiki/event#640---detect-local-diurnal-civil-twilight-start),
[Polar day/night Sun](https://github.com/FrankThomasTveter/astro-api/wiki/event#900---detect-local-polar-sun-day-start),
[Polar day/night Moon](https://github.com/FrankThomasTveter/astro-api/wiki/event#940---detect-local-polar-lunar-day-start),
[Apparent Solar/Lunar time](https://github.com/FrankThomasTveter/astro-api/wiki/event#750---detect-local-diurnal-sun-azimuth-0north-90east),
[Moon Orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#200---detect-moon-in-perigee),
[Moon Equinoxes](https://github.com/FrankThomasTveter/astro-api/wiki/event#290---detect-northern-lunastice),
[Solar eclipse](https://github.com/FrankThomasTveter/astro-api/wiki/event#980---detect-local-solar-eclipse-minocc-maxocc),
[Lunar eclipse](https://github.com/FrankThomasTveter/astro-api/wiki/event#550---detect-lunar-eclipse-minocc-maxocc),
[Earth orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#150---detect-northern-solstice),
[Mercury orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#300---detect-mercury-inferior-conjunction),
[Venus orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#340---detect-venus-inferior-conjunction),
[Mars orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#380---detect-mars-conjunction),
[Jupiter orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#420---detect-jupiter-conjunction),
[Saturn orbit](https://github.com/FrankThomasTveter/astro-api/wiki/event#460---detect-saturn-conjunction),
[Transit Mercury/Venus](https://github.com/FrankThomasTveter/astro-api/wiki/event#500---detect-mercury-transit-anywhere-on-earth),
[Moon/Sun state](https://github.com/FrankThomasTveter/astro-api/wiki/event#100---report-local-initial-moon-state),
[Solar system state](https://github.com/FrankThomasTveter/astro-api/wiki/event#1000---report-local-tc-ef-solar-system-positions-at-time-increment)  

***

## `cgi-bin/event.pl` interface

All times are in UTC. Coordinates are given with east and north as positive values.

A `cgi-bin/event.pl?` URL-request has the following parameters:
* **eventStart**:   start time given as "YYYY-MM-DDTHH:MI:SSZ"
* **eventSearch**:  event search code; -1:previous, +1:next, 0: both, +2:until **eventStop**
* **eventStop**:    report all events until **eventStop** given as "YYYY-MM-DDTHH:MI:SSZ", must only be present if **eventSearch**=+2.
* **eventId**:      requested event id (SEE TABLES BELOW)
* **eventVal**\<N\>:  input data (SEE TABLES BELOW) array, where \<N\> is the array index. Too high array indexes are ignored.
* **debug**:  report CPU-usage: `1`, no hints: '-1'.

Several event-requests can be processed in the same URL by 
assigning a sequence number immediately 
after **event** in the parameter name, for instance **event3Id** or **event3Val1**.
If sequence numbers are used, parameters without sequence numbers indicate default values and are not processed as a separate request. An event is processed when the sequence number changes, so default values should appear before the sequence number changes. The length of the URL query_string is limited to 1000 characters.

The XML output contains a list of the events found, with attributes referring to the input URL parameters:
* **Seq** : sequence number
* **Id** : same as **eventId**
* **Start** : same as **eventStart** time
* **Stop** : same as **eventStop** time
* **Search** : same as **eventSearch**
* **Val1** : same as **eventVal1**
* **Val2** : same as **eventVal2**
* **Val3** : same as **eventVal3**
* **Val4** : same as **eventVal4**
* **Val5** : same as **eventVal5**
* **reports** : number of reports in the event
* **cost** : CPU cost in milliseconds, if debug-mode is active

Each event contains reports with data attributes:
* **no** : report number, unique to the event
* **time** : time of the event as "YYYY-MM-DDTHH:MI:SSZ"
* **repId** : report identification, SEE TABLES BELOW for details
* **repVal** : report value
* **hint** : a redundant description of the report

### `cgi-bin/event.pl` example

This is an example of a `cgi-bin/event.pl?` request: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=600;event3Id=610;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=600;event3Id=610;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=600;event3Id=610;))
with the resulting XML output:

    <?xml version="1.0" encoding="utf-8"?>
      <astrodata xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://astro.met.no" xsi:schemaLocation="http://astro.met.no/astro event.xsd"><meta licenseurl="1"/>
       <Event Seq="1" Start="2014-10-10T10:10:10Z" Search="1" reports="3" Id="600" cost="4ms" Val1="60" Val2="0" Val3="0">
        <Report no="1" time="2014-10-11T06:29:11Z" repId="600" hint="2014/10/11 06:29:11 LOCAL DIURNAL SUN RISE"/>
        <Report no="2" time="2014-10-11T06:29:11Z" repId="601" repVal="102.656930789" hint="2014/10/11 06:29:11 LOCAL DIURNAL SUN RISE (Solar azimuth)"/>
        <Report no="3" time="2014-10-11T06:29:11Z" repId="602" repVal="-0.566420847" hint="2014/10/11 06:29:11 LOCAL DIURNAL SUN RISE (Solar limb elevation)"/>
       </Event>
       <Event Seq="3" Start="2014-10-10T10:10:10Z" Search="1" reports="3" Id="610" cost="0ms" Val1="60" Val2="0" Val3="0">
        <Report no="1" time="2014-10-10T17:06:04Z" repId="610" hint="2014/10/10 17:06:04 LOCAL DIURNAL SUN SET"/>
        <Report no="2" time="2014-10-10T17:06:04Z" repId="611" repVal="257.770941159" hint="2014/10/10 17:06:04 LOCAL DIURNAL SUN SET (Solar azimuth)"/>
        <Report no="3" time="2014-10-10T17:06:04Z" repId="612" repVal="-0.56637746" hint="2014/10/10 17:06:04 LOCAL DIURNAL SUN SET (Solar limb elevation)"/>
       </Event>
      </astrodata>

***

### 80 - REPORT LOCAL VISIBLE MOON IN PERIOD

URL arguments: 
* **eventid**=80;
* **eventVal1**=<geographic latitude of observer (deg)>;
* **eventVal2**=<geographic longitude of observer (deg)>;
* **eventVal3**=<height of observer above reference ellipsoide (km)>

XML output:
* **repId**=80 : **repVal** = hours visible moon in period
* **repId**=81 : Moon rise.
* **repId**=84 : Lunar azimuth
* **repId**=85 : Lunar elevation of upper limb
* **repId**=86 : Lunar illumination
* **repId**=87 : Moon set.
* **repId**=90 : Lunar azimuth
* **repId**=91 : Lunar elevation of upper limb
* **repId**=92 : Lunar illumination

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=80;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=80;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=80;)).
 
***

### 100 - REPORT LOCAL INITIAL MOON STATE

URL arguments:
* **eventid**=100;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;`
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;`

XML report output:  
* **repId**=100 : if (**repVal** >= 1) "moon is above horison", (**repVal** <=-1) "moon is below"
* **repId**=101 : if (**repVal** >= 1) "lunar polar day", (**repVal** ==0) "no lunar polar effect", (**repVal** <=-1) "lunar polar night"
* **repId**=102 : moon phase (0<=**repVal**<25 = "waxing crescent", 25<=**repVal**<50="waxing gibbous",50<=**repVal**<75="waning gibbous",75<=**repVal**<100="waning crescent")
* **repId**=103 : **repVal** = shadow azimunth (deg, 0="sun up", 90="sun right", 180="sun down",270="sun left")
* **repId**=104 : **repVal** = shadow elevation (deg, -90="100% shadow", 0="50% shadow", 90="0% shadow")

***

### 110 - REPORT LOCAL TC EF MOON POSITION AT TIME INCREMENT

 URL arguments: 
* **eventid**=110;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<time increment (days)\>

XML output:
* **repId**=110 : **repVal** = \<moon elevation of upper limb (deg)\>
* **repId**=111 : **repVal** = \<moon azimuth (deg)\>
* **repId**=112 : **repVal** = \<moon range (km)\>
* **repId**=113 : **repVal** = shadow azimunth (deg, 0="sun up", 90="sun right", 180="sun down",270="sun left")
* **repId**=114 : **repVal** = shadow elevation (deg, -90="100% shadow", 0="50% shadow", 90="0% shadow")
* **repId**=115 : moon phase (0<=**repVal**<25 = "waxing crescent", 25<=**repVal**<50="waxing gibbous",50<=**repVal**<75="waning gibbous",75<=**repVal**<100="waning crescent")

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=110;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=110;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=110;)).

***
 
### 120 - REPORT LOCAL INITIAL SUN STATE

URL arguments:
* **eventid**=120;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=120 : if (repVal \>= 1) "sun is above horison" (repVal \<=-1) "sun is below"
* **repId**=121 : if (repVal \>= 1) "polar day" (repVal =0) "no polar effect" (repVal\<=-1) "polar night"

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=120;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=120;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=120;)).

### 130 - REPORT LOCAL TC EF SUN POSITION AT TIME INCREMENT

URL arguments:
* **eventid**=130;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<time increment (days)\>

XML output:  
* **repId**=130 : **repVal** = \<sun elevation of upper limb(deg)\>
* **repId**=131 : **repVal** = \<sun azimuth (deg)\>
* **repId**=132 : **repVal** = \<sun range (km)\>

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=130;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=130;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=2;eventStop=2014-10-11T10:10:10Z;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventId=130;)).

***

### 140 - REPORT LOCAL VISIBLE SUN IN PERIOD

URL arguments:
* **eventid**=140;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=140 : **repVal** = \<hours visible sun in period\>
* **repId**=141 : Sun rise.
* **repId**=142 : Solar azimuth
* **repId**=143 : Solar elevation of upper limb.
* **repId**=145 : Sun set.
* **repId**=146 : Solar azimuth
* **repId**=147 : Solar elevation of upper limb.

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=140;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=140;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;event1Id=140;)).

***
 
### 150 - DETECT NORTHERN SOLSTICE

URL arguments:
* **eventid**=150

XML output:  
* **repId**=150 : event found

### 160 - DETECT ASCENDING SOLAR EQUINOX

URL arguments:
* **eventid**=160

XML output:  
* **repId**=160 : event found

### 170 - DETECT SOUTHERN SOLSTICE

URL arguments:
* **eventid**=170

XML output:  
* **repId**=170 : event found

### 180 - DETECT DESCENDING SOLAR EQUINOX

URL arguments:
* **eventid**=180

XML output:  
* **repId**=180 : event found

### 190 - DETECT EARTH IN PERIHELION

URL arguments:
* **eventid**=190

XML output:  
* **repId**=190 : **repVal** = \<sun range (km)\>

### 195 - DETECT EARTH IN APHELION

URL arguments:
* **eventid**=195

XML output:  
* **repId**=195 : **repVal** = \<sun range (km)\>

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=150;event2Id=160;event3Id=170;event4Id=180;event5Id=190;event6Id=195;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=150;event2Id=160;event3Id=170;event4Id=180;event5Id=190;event6Id=195;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=150;event2Id=160;event3Id=170;event4Id=180;event5Id=190;event6Id=195;)).

***

### 200 - DETECT MOON IN PERIGEE

URL arguments:
* **eventid**=200

XML output:  
* **repId**=200 : **repVal** = \<moon range (km)\>

### 205 - DETECT MOON IN APOGEE

URL arguments:
* **eventid**=205

XML output:  
* **repId**=205 : **repVal** = \<moon range (km)\>
   
### 210 - DETECT NEW MOON (PHASE=0/100)

URL arguments:
* **eventid**=210

XML output:  
* **repId**=210 : event found

### 220 - DETECT FIRST QUARTER MOON (PHASE=25)

URL arguments:
* **eventid**=220

XML output:  
* **repId**=220 : event found

### 230 - DETECT FULL MOON (PHASE=50)

URL arguments:
* **eventid**=230

XML output:  
* **repId**=230 : event found

### 240 - DETECT LAST QUARTER MOON (PHASE=75)

URL arguments:
* **eventid**=240

XML output:  
* **repId**=240 : event found

### 250 - DETECT MOON PHASE (0 TO 100)

URL arguments:
* **eventid**=250;
* **eventVal1**=\<target moon phase\>

XML output:  
* **repId**=250 : event found

### 260 - DETECT MOON ILLUMINATION MINIMUM

URL arguments:
* **eventid**=260

XML output:  
* **repId**=260 : event found

### 270 - DETECT MOON ILLUMINATION MAXIMUM

URL arguments:
* **eventid**=270

XML output:  
* **repId**=270 : event found

### 280 - DETECT MOON ILLUMINATION (0 TO 100)

URL arguments:
* **eventid**=280;
* **eventVal1**=\<target moon illumination\>

XML output:  
* **repId**=280 : event found

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=210;event2Id=220;event3Id=230;event4Id=240;event5Id=250;event5Val1=54.321;event6Id=260;event7Id=270;event8Id=280;event8Val1=12.345;event9Id=200;event10Id=205;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=210;event2Id=220;event3Id=230;event4Id=240;event5Id=250;event5Val1=54.321;event6Id=260;event7Id=270;event8Id=280;event8Val1=12.345;event9Id=200;event10Id=205;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=210;event2Id=220;event3Id=230;event4Id=240;event5Id=250;event5Val1=54.321;event6Id=260;event7Id=270;event8Id=280;event8Val1=12.345;event9Id=200;event10Id=205;)).

***

### 290 - DETECT NORTHERN LUNASTICE

URL arguments:
* **eventid**=290

XML output:  
* **repId**=290 : event found

### 292 - DETECT ASCENDING LUNAR EQUINOX

URL arguments:
* **eventid**=292

XML output:  
* **repId**=292 : event found

### 294 - DETECT SOUTHERN LUNASTICE

URL arguments:
* **eventid**=294

XML output:  
* **repId**=294 : event found

### 296 - DETECT DESCENDING LUNAR EQUINOX

URL arguments:
* **eventid**=296

XML output:  
* **repId**=296 : event found


Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=290;event2Id=292;event3Id=294;event4Id=296;event5Id=200;event6Id=205;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=290;event2Id=292;event3Id=294;event4Id=296;event5Id=200;event6Id=205;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=290;event2Id=292;event3Id=294;event4Id=296;event5Id=200;event6Id=205;)).

***

### 300 - DETECT MERCURY INFERIOR CONJUNCTION

URL arguments:
* **eventid**=300

XML output:  
* **repId**=300 : event found

### 310 - DETECT MERCURY SUPERIOR CONJUNCTION

URL arguments:
* **eventid**=310

XML output:  
* **repId**=310 : event found

### 320 - DETECT MERCURY GREATEST WESTERN ELONGATION

URL arguments:
* **eventid**=320

XML output:  
* **repId**=320 : event found

### 330 - DETECT MERCURY GREATEST EASTERN ELONGATION

URL arguments:
* **eventid**=330

XML output:  
* **repId**=330 : event found
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=300;event2Id=310;event3Id=320;event4Id=330;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=300;event2Id=310;event3Id=320;event4Id=330;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=300;event2Id=310;event3Id=320;event4Id=330;)).

***

### 340 - DETECT VENUS INFERIOR CONJUNCTION

URL arguments:
* **eventid**=340

XML output:  
* **repId**=340 : event found

### 350 - DETECT VENUS GREATEST WESTERN ELONGATION

URL arguments:
* **eventid**=350

XML output:  
* **repId**=350 : event found

### 360 - DETECT VENUS SUPERIOR CONJUNCTION

URL arguments:
* **eventid**=360

XML output:  
* **repId**=360 : event found

### 370 - DETECT VENUS GREATEST EASTERN ELONGATION

URL arguments:
* **eventid**=370

XML output:  
* **repId**=370 : event found
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=340;event2Id=350;event3Id=360;event4Id=370;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=340;event2Id=350;event3Id=360;event4Id=370;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=340;event2Id=350;event3Id=360;event4Id=370;)).

***

### 380 - DETECT MARS CONJUNCTION

URL arguments:
* **eventid**=380

XML output:  
* **repId**=380 : event found

### 390 - DETECT MARS WESTERN QUADRATURE

URL arguments:
* **eventid**=390

XML output:  
* **repId**=390 : event found

### 400 - DETECT MARS OPPOSITION

URL arguments:
* **eventid**=400

XML output:  
* **repId**=400 : event found

### 410 - DETECT MARS EASTERN QUADRATURE

URL arguments:
* **eventid**=410

XML output:  
* **repId**=410 : event found
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=380;event2Id=390;event3Id=400;event4Id=410;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=380;event2Id=390;event3Id=400;event4Id=410;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=380;event2Id=390;event3Id=400;event4Id=410;)).
***

### 420 - DETECT JUPITER CONJUNCTION

URL arguments:
* **eventid**=420

XML output:  
* **repId**=420 : event found

### 430 - DETECT JUPITER WESTERN QUADRATURE

URL arguments:
* **eventid**=430

XML output:  
* **repId**=430 : event found

### 440 - DETECT JUPITER OPPOSITION

URL arguments:
* **eventid**=440

XML output:  
* **repId**=440 : event found

### 450 - DETECT JUPITER EASTERN QUADRATURE

URL arguments:
* **eventid**=450

XML output:  
* **repId**=450 : event found
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=420;event2Id=430;event3Id=440;event4Id=450;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=420;event2Id=430;event3Id=440;event4Id=450;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=420;event2Id=430;event3Id=440;event4Id=450;)).

***

### 460 - DETECT SATURN CONJUNCTION

URL arguments:
* **eventid**=460

XML output:  
* **repId**=460 : event found

### 470 - DETECT SATURN WESTERN QUADRATURE

URL arguments:
* **eventid**=470

XML output:  
* **repId**=470 : event found

### 480 - DETECT SATURN OPPOSITION

URL arguments:
* **eventid**=480

XML output:  
* **repId**=480 : event found

### 490 - DETECT SATURN EASTERN QUADRATURE

URL arguments:
* **eventid**=490

XML output:  
* **repId**=490 : event found
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=460;event2Id=470;event3Id=480;event4Id=490;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=460;event2Id=470;event3Id=480;event4Id=490;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=460;event2Id=470;event3Id=480;event4Id=490;)).

***

### 500 - DETECT MERCURY TRANSIT (ANYWHERE ON EARTH)

URL arguments:
* **eventid**=500

XML output:  
* **repId**=500 : transit starts
* **repId**=501 : transit ends

### 520 - DETECT VENUS TRANSIT (ANYWHERE ON EARTH)

URL arguments:
* **eventid**=520

XML output:  
* **repId**=520 : transit starts
* **repId**=521 : transit ends
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=500;event2Id=520;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=500;event2Id=520;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=500;event2Id=520;)).

***

### 550 - DETECT LUNAR ECLIPSE (MINOCC MAXOCC)

URL arguments:
* **eventid**=550;
* **eventVal1**=\<minimum occultation (0 to 100)\>;
* **eventVal2**=\<maximum occultation (0 to 100)\>

XML output:  
* **repId**=550 : penumbra contact starts (P1)
* **repId**=551 : umbra contact starts (U1)
* **repId**=552 : total eclipse starts (U2)
* **repId**=553 : **repVal** = \<maximum occultation\>
* **repId**=554 : total eclipse stops (U3)
* **repId**=555 : umbra contact stops (U4)
* **repId**=556 : penumbra contact stops (P2)

### 560 - DETECT LUNAR ECLIPSE

URL arguments:
* **eventid**=560

XML output:  
* **repId**=560 : penumbra contact starts (P1)
* **repId**=561 : umbra contact starts (U1)
* **repId**=562 : total eclipse starts (U2)
* **repId**=563 : **repVal** = \<maximum occultation\>
* **repId**=564 : total eclipse stops (U3)
* **repId**=565 : umbra contact stops (U4)
* **repId**=566 : penumbra contact stops (P2)
      
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=550;event1Val1=10.0;event1Val2=100.0;event2Id=560;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=550;event1Val1=10.0;event1Val2=100.0;event2Id=560;) 
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=550;event1Val1=10.0;event1Val2=100.0;event2Id=560;)).

***

### 600 - DETECT LOCAL DIURNAL SUN RISE

URL arguments:
* **eventid**=600;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=600 : event found
* **repId**=601 : Solar azimuth
* **repId**=602 : Solar elevation of upper limb.

### 610 - DETECT LOCAL DIURNAL SUN SET

URL arguments:
* **eventid**=610;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=610 : event found
* **repId**=611 : Solar azimuth
* **repId**=612 : Solar elevation of upper limb.

### 620 - DETECT LOCAL DIURNAL MAXIMUM SOLAR ELEVATION

URL arguments:
* **eventid**=620;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=620 : **repVal** = \<maximum solar elevation of upper limb (deg)\>
* **repId**=621 : Solar azimuth
* **repId**=622 : Solar elevation of upper limb.

### 630 - DETECT LOCAL DIURNAL MINIMUM SOLAR ELEVATION

URL arguments:
* **eventid**=630;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=630 : **repVal** = \<minimum solar elevation of upper limb (deg)\>
* **repId**=631 : Solar azimuth
* **repId**=632 : Solar elevation of upper limb.

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=600;event2Id=610;event3Id=620;event4Id=630;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=600;event2Id=610;event3Id=620;event4Id=630;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=600;event2Id=610;event3Id=620;event4Id=630;)).

***

### 640 - DETECT LOCAL DIURNAL CIVIL TWILIGHT START

URL arguments:
* **eventid**=640;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=640 : event found
* **repId**=641 : Solar azimuth
* **repId**=642 : Solar elevation of upper limb.

### 650 - DETECT LOCAL DIURNAL CIVIL TWILIGHT STOP

URL arguments:
* **eventid**=650;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=650 : event found
* **repId**=651 : Solar azimuth
* **repId**=652 : Solar elevation of upper limb.

### 660 - DETECT LOCAL DIURNAL NAUTICAL TWILIGHT START

URL arguments:
* **eventid**=660;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=660 : event found
* **repId**=661 : Solar azimuth
* **repId**=662 : Solar elevation of upper limb.

### 670 - DETECT LOCAL DIURNAL NAUTICAL TWILIGHT STOP

URL arguments:
* **eventid**=670;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=670 : event found
* **repId**=671 : Solar azimuth
* **repId**=672 : Solar elevation of upper limb.

### 680 - DETECT LOCAL DIURNAL ASTRONOMICAL TWILIGHT START

URL arguments:
* **eventid**=680;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=680 : event found
* **repId**=681 : Solar azimuth
* **repId**=682 : Solar elevation of upper limb.

### 690 - DETECT LOCAL DIURNAL ASTRONOMICAL TWILIGHT STOP

URL arguments:
* **eventid**=690;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=690 : event found
* **repId**=691 : Solar azimuth
* **repId**=692 : Solar elevation of upper limb.

### 700 - DETECT LOCAL DIURNAL NIGHT START

URL arguments:
* **eventid**=700;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=700 : event found
* **repId**=701 : Solar azimuth
* **repId**=702 : Solar elevation of upper limb.

### 710 - DETECT LOCAL DIURNAL NIGHT STOP

URL arguments:
* **eventid**=710;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=710 : event found
* **repId**=711 : Solar azimuth
* **repId**=712 : Solar elevation of upper limb.

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=640;event2Id=650;event3Id=660;event4Id=670;event5Id=680;event6Id=690;event7Id=700;event8Id=710;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=640;event2Id=650;event3Id=660;event4Id=670;event5Id=680;event6Id=690;event7Id=700;event8Id=710;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=640;event2Id=650;event3Id=660;event4Id=670;event5Id=680;event6Id=690;event7Id=700;event8Id=710;)).

***

### 750 - DETECT LOCAL DIURNAL SUN AZIMUTH (0=NORTH, 90=EAST)

URL arguments:
* **eventid**=750;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<sun azimuth (deg)\>

XML output:  
* **repId**=750 : event found

### 760 - DETECT LOCAL DIURNAL APPARENT SOLAR TIME

URL arguments:
* **eventid**=760;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<apparent solar time (0 to 24)\>

XML output:  
* **repId**=760 : event found

### 770 - DETECT LOCAL DIURNAL APPARENT LUNAR TIME

URL arguments:
* **eventid**=770;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<apparent lunar time (0 to 24)\>

XML output:  
* **repId**=770 : event found

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=12.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=750;event2Val4=11.1;event2Id=760;event3Val4=12.0;event3Id=770;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=12.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=750;event2Val4=11.1;event2Id=760;event3Val4=12.0;event3Id=770;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=12.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=750;event2Val4=11.1;event2Id=760;event3Val4=12.0;event3Id=770;)).

***


### 800 - DETECT LOCAL DIURNAL MOON RISE

URL arguments:
* **eventid**=800;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=800 : event found
* **repId**=803 : Lunar azimuth
* **repId**=804 : Lunar elevation of upper limb
* **repId**=805 : Lunar illumination

### 810 - DETECT LOCAL DIURNAL MOON SET

URL arguments:
* **eventid**=810;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=810 : event found
* **repId**=813 : Lunar azimuth
* **repId**=814 : Lunar elevation of upper limb
* **repId**=815 : Lunar illumination

### 820 - DETECT LOCAL DIURNAL MAXIMUM MOON ELEVATION

URL arguments:
* **eventid**=820;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=820 : **repVal** = \<maximum moon elevation of upper limb\>
* **repId**=823 : Lunar azimuth
* **repId**=824 : Lunar elevation of upper limb
* **repId**=825 : Lunar illumination

### 830 - DETECT LOCAL DIURNAL MINIMUM MOON ELEVATION

URL arguments:
* **eventid**=830;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=830 : **repVal** = \<minimum moon elevation of upper limb\>
* **repId**=833 : Lunar azimuth
* **repId**=834 : Lunar elevation of upper limb
* **repId**=835 : Lunar illumination

### 840 - DETECT LOCAL DIURNAL MOON AZIMUTH (0=NORTH, 90=EAST)

URL arguments:
* **eventid**=840;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<moon azimuth (deg)\>

XML output:  
* **repId**=840 : event found

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=90;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=800;event2Id=810;event3Id=820;event4Id=830;event5Id=840;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=90;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=800;event2Id=810;event3Id=820;event4Id=830;event5Id=840;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=90;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=800;event2Id=810;event3Id=820;event4Id=830;event5Id=840;)).

***
      

### 900 - DETECT LOCAL POLAR SUN DAY START
URL arguments:
* **eventid**=900;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=900 : event found
* **repId**=901 : previous sun rise
* **repId**=902 : Solar azimuth
* **repId**=903 : Solar elevation of upper limb.

### 910 - DETECT LOCAL POLAR SUN DAY STOP

URL arguments:
* **eventid**=910;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=910 : event found
* **repId**=911 : next sun set
* **repId**=912 : Solar azimuth
* **repId**=913 : Solar elevation of upper limb.

### 920 - DETECT LOCAL POLAR SUN NIGHT START

URL arguments:
* **eventid**=920;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=920 : event found
* **repId**=921 : previous sun set
* **repId**=922 : Solar azimuth
* **repId**=923 : Solar elevation of upper limb.


### 930 - DETECT LOCAL POLAR SUN NIGHT STOP

URL arguments:
* **eventid**=930;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=930 : event found
* **repId**=931 : next sun rise
* **repId**=932 : Solar azimuth
* **repId**=933 : Solar elevation of upper limb.

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=70.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=900;event2Id=910;event3Id=920;event4Id=930;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=70.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=900;event2Id=910;event3Id=920;event4Id=930;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=70.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=900;event2Id=910;event3Id=920;event4Id=930;)).

***

### 940 - DETECT LOCAL POLAR LUNAR DAY START

URL arguments:
* **eventid**=940;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=940 : event found
* **repId**=941 : previous moon rise

### 950 - DETECT LOCAL POLAR LUNAR DAY STOP

URL arguments:
* **eventid**=950;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=950 : event found
* **repId**=951 : next moon set

### 960 - DETECT LOCAL POLAR LUNAR NIGHT START

URL arguments:
* **eventid**=960;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=960 : event found
* **repId**=961 : previous moon set

### 970 - DETECT LOCAL POLAR LUNAR NIGHT STOP

URL arguments:
* **eventid**=970;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=970 : event found
* **repId**=971 : next moon rise
 
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=75.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=940;event2Id=950;event3Id=960;event4Id=970;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=75.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=940;event2Id=950;event3Id=960;event4Id=970;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=75.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=940;event2Id=950;event3Id=960;event4Id=970;)).

***

### 980 - DETECT LOCAL SOLAR ECLIPSE (MINOCC MAXOCC)

URL arguments:
* **eventid**=980;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<minimum occultation (0 to 100)\>;
* **eventVal5**=\<maximum occultation (0 to 100)\>

XML output:  
* **repId**=980 : partial solar eclipse starts
* **repId**=981 : total solar eclipse starts
* **repId**=982 : **repVal** = \<maximum occultation\>
* **repId**=983 : total solar eclipse stops
* **repId**=984 : partial solar eclipse stops

### 990 - DETECT LOCAL SOLAR ECLIPSE

URL arguments:
* **eventid**=990;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>

XML output:  
* **repId**=990 : partial solar eclipse starts
* **repId**=991 : total solar eclipse starts
* **repId**=992 : **repVal** = \<maximum occultation\>
* **repId**=993 : total solar eclipse stops
* **repId**=994 : partial solar eclipse stops
 
Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=980;event1Val4=10.0;event1Val5=100.0;event2Id=990;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=980;event1Val4=10.0;event1Val5=100.0;event2Id=990;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventStart=2014-10-10T10:10:10Z;eventSearch=1;event1Id=980;event1Val4=10.0;event1Val5=100.0;event2Id=990;)).

***

### 1000 - REPORT LOCAL TC EF SOLAR SYSTEM POSITIONS AT TIME INCREMENT

URL arguments:
* **eventid**=1000;
* **eventVal1**=\<geographic latitude of observer (deg)\>;
* **eventVal2**=\<geographic longitude of observer (deg)\>;
* **eventVal3**=\<height of observer above reference ellipsoide (km)\>;
* **eventVal4**=\<time increment (days)\>
* **eventVal5**=\<number of planets (0..9)\>

XML output:  
* **repId**=1000 : **repVal** = \<sun elevation (deg)\>
* **repId**=1001 : **repVal** = \<sun azimuth (deg)\>
* **repId**=1002 : **repVal** = \<sun range (km)\>
* **repId**=1010 : **repVal** = \<mercury elevation (deg)\>
* **repId**=1011 : **repVal** = \<mercury azimuth (deg)\>
* **repId**=1012 : **repVal** = \<mercury range (km)\>
* **repId**=1013 : **repVal** = \<mercury illumination (%)\>
* **repId**=1020 : **repVal** = \<venus elevation (deg)\>
* **repId**=1021 : **repVal** = \<venus azimuth (deg)\>
* **repId**=1022 : **repVal** = \<venus range (km)\>
* **repId**=1023 : **repVal** = \<venus illumination (%)\>
* **repId**=1030 : **repVal** = \<moon elevation (deg)\>
* **repId**=1031 : **repVal** = \<moon azimuth (deg)\>
* **repId**=1032 : **repVal** = \<moon range (km)\>
* **repId**=1033 : **repVal** = \<moon illumination (%)\>
* **repId**=1040 : **repVal** = \<mars elevation (deg)\>
* **repId**=1041 : **repVal** = \<mars azimuth (deg)\>
* **repId**=1042 : **repVal** = \<mars range (km)\>
* **repId**=1043 : **repVal** = \<mars illumination (%)\>
* **repId**=1050 : **repVal** = \<jupiter elevation (deg)\>
* **repId**=1051 : **repVal** = \<jupiter azimuth (deg)\>
* **repId**=1052 : **repVal** = \<jupiter range (km)\>
* **repId**=1060 : **repVal** = \<saturn elevation (deg)\>
* **repId**=1061 : **repVal** = \<saturn azimuth (deg)\>
* **repId**=1062 : **repVal** = \<saturn range (km)\>
* **repId**=1070 : **repVal** = \<uranus elevation (deg)\>
* **repId**=1071 : **repVal** = \<uranus azimuth (deg)\>
* **repId**=1072 : **repVal** = \<uranus range (km)\>
* **repId**=1080 : **repVal** = \<neptun elevation (deg)\>
* **repId**=1081 : **repVal** = \<neptun azimuth (deg)\>
* **repId**=1082 : **repVal** = \<neptun range (km)\>
* **repId**=1090 : **repVal** = \<pluto elevation (deg)\>
* **repId**=1091 : **repVal** = \<pluto azimuth (deg)\>
* **repId**=1092 : **repVal** = \<pluto range (km)\>

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventId=1000;](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventId=1000;)
([test](http://157.249.177.163/astro/cgi-bin/event.pl/?debug=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;eventVal4=0.1;eventVal5=3;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventId=1000;)).

***

# `cgi-bin/event_json.pl` documentation

This script works similar to `cgi-bin/event.pl`, except that the output is in the `json` format.