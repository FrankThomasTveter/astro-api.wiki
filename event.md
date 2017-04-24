
# **astro-api** event documentation

## Interface

All times are in UTC. Coordinates are given with east and north as positive values.

A `cgi-bin/event.pl?` URL-request has the following parameters:
* **eventStart**:   start time given as "YYYY-MM-DDTHH:MI:SSZ"
* **eventSearch**:  event search code; -1:previous, +1:next, 0: both, +2:until eventStop
* **eventStop**:    report all events until eventStop given as "YYYY-MM-DDTHH:MI:SSZ", must only be present if eventSearch=+2.
* **eventId**:      requested event id (SEE TABLES BELOW)
* **eventVal**`<N>`:  input data (SEE TABLES BELOW) array, where `<N>` is the array index.
* **debug**:  report CPU-usage: `1` for active otherwise inactive.

Several event-requests can be processed in the same URL by 
assigning a sequence number (from 1 to 9) immediately 
after **event** in the parameter name, for instance **event3Id** or **event3Val1**.
If sequence numbers are used, parameters without sequence numbers indicate default values and are not processed as a seperate request.

The XML output contains a list of the events found, with attributes referring to the input URL parameters:
* **Seq** : sequence number
* **Id** : echo of **eventId**
* **Start** : echo of **eventStart** time
* **Stop** : echo of **eventStop** time
* **Search** : echo of **eventSearch**
* **Val1** : echo of **eventVal1**
* **Val2** : echo of **eventVal2**
* **Val3** : echo of **eventVal3**
* **Val4** : echo of **eventVal4**
* **Val5** : echo of **eventVal5**
* **reports** : number of reports in the event
* **cost** : CPU cost in milliseconds, if debug-mode is active

Each event contains reports with data attributes:
* **no** : report number, unique to the event
* **time** : time of the event as "YYYY-MM-DDTHH:MI:SSZ"
* **repId** : report identification, SEE TABLES BELOW for details
* **repVal** : report value
* **hint** : a redundant description of the report

### Example of `cgi-bin/event.pl?` URL

This is an example of a `cgi-bin/event.pl?` [URL](http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;event1Id=600;event3Id=610;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;):

    http://astro.met.no/astro/cgi-bin/event.pl/?debug=1;event1Id=600;event3Id=610;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;

And this is the resulting XML output:  

    <astrodata xsi:schemaLocation="http://astro.met.no/astro event.xsd"><meta licenseurl="1"/>  
      <Event Seq="1" Id="600" Start="2014-10-10T10:10:10Z" Search="1" Val1="60.0" Val2="0.0" Val3="0.0" reports="1" cost="9.8ms">  
        <Report no="1" time="2014-10-11T06:29:11Z" repId="600" hint="2014/10/11 06:29:11 LOCAL DIURNAL SUN RISE"/>  
      </Event>  
      <Event Seq="3" Id="610" Start="2014-10-10T10:10:10Z" Search="1" Val1="60.0" Val2="0.0" Val3="0.0" reports="1" cost="5.3ms">  
        <Report no="1" time="2014-10-10T17:06:04Z" repId="610" hint="2014/10/10 17:06:04 LOCAL DIURNAL SUN SET"/>  
      </Event>  
    </astrodata>  

***

### 100 REPORT LOCAL INITIAL MOON STATE

URL arguments:
* **eventid**`=100;`
* **eventVal1**`=<latitude of observer (deg)>;`
* **eventVal2**`=<longtitude of observer (deg)>;`
* **eventVal3**`=<height of observer (deg)>;`

XML report output:  
* **repId**`=100` : if (**repVal**` >= 1`) "moon is above horison", (**repVal**` <=-1`) "moon is below"
* **repId**`=101` : if (**repVal**` >= 1`) "lunar polar day", (**repVal**` ==0`) "no lunar polar effect", (**repVal**` <=-1`) "lunar polar night"
* **repId**`=102` : moon phase (`0<=`**repVal**`<25` = "waxing crescent", `25<=`**repVal**`<50`="waxing gibbous",`50<=`**repVal**`<75`="waning gibbous",`75<=`**repVal**`<100`="waning crescent")

### 105 REPORT LOCAL VISIBLE MOON IN PERIOD

URL arguments: 
* **eventid**`=105;`
* **eventVal1**`=<latitude of observer (deg)>;`
* **eventVal2**`=<longtitude of observer (deg)>;`
* **eventVal3**`=<height of observer (deg)>`

XML output:
* **Id=105** : **repVal** = hours visible moon in period
* **Id=106** : Moon rise.
* **Id=107** : Moon set.

Example: [http://astro.met.no/astro/cgi-bin/event.pl/?event1Id=100;event2Id=105;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;](http://astro.met.no/astro/cgi-bin/event.pl/?event1Id=100;event2Id=105;eventStart=2014-10-10T10:10:10Z;eventSearch=1;eventVal1=60.0;eventVal2=0.0;eventVal3=0.0;).
 
***

