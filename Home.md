# **astro-api** standalone webservice for **yr.no**

The astro-api repository contains the software that makes the astronomical calculations for `yr.no` on demand, serving some 50,000 new requests per hour. The astro-api software uses the unbeatable JPL ephemeride tables and the top notch SOFA astronomical library, along with state of the art algorithms for quick and precise searches, all to provide you with high quality astronomical data in a split second. Typical astronomical data is the sun/moon rise/set, twilight, polar day/night, moon phase, eclipse, solstice times. 

The astro-api repository contains all code and setup instructions for installing and running the **astro-api** on an Apache2 webserver on Ubuntu Xenial. The repository also contains a wep-page demonstration which is available online at [http://astro.met.no/astro](http://astro.met.no/astro).

The **astro-api** can basically be used in two ways, either by `cgi-bin/event.pl` to find the time of an astronomical **event**, like the time of next [Moon phases](http://astro.met.no/astro/cgi-bin/event.pl?debug=1&eventSearch=1&event1Id=210&event2Id=220&event3Id=230&event4Id=240), or `cgi-bin/state.pl` to get the **state** of the [solar system](http://astro.met.no/astro/cgi-bin/state.pl?lat=59.9&lon=10.6&hgt=0&dtg=2017-04-26T11%3A57%3A32.000Z&dtg=2017-04-26T12%3A57%3A32.000Z) at given times. Legacy calls to former `api.met.no/sunrise` are supported by `cgi-bin/short.pl`.

More information:
* [astro-api **binaries installation** documentation](Installation-of-binaries) (quick installation)
* [astro-api **manual installation** documentation](installation)
* [astro-api **Docker installation** documentation](docker)
* [`cgi-bin/short.pl` documentation](short)
* [`cgi-bin/small.pl` documentation](small)
* [`cgi-bin/event.pl` documentation](event)
* [`cgi-bin/state.pl` documentation](state)
* [notifications](notifications)

[RSS feed](https://github.com/FrankThomasTveter/astro-api/wiki.atom)

