# **astro-api** standalone webservice for **yr.no**

The astro-api repository contains all code and setup instructions for installing and running the **astro-api** for yr.no on an Apache2 webserver on Ubuntu Xenial. The repository also contains a wep-page demonstration which is available online at [http://astro.met.no/astro](http://astro.met.no/astro).

The **astro-api** can basically be used in two ways, either to find the time of an astronomical **event**, like the time of next maximum/minimum [lunar illumination](http://astro.met.no/astro/cgi-bin/event.pl?debug=1&eventVal1=59.9&eventVal2=10.65&eventVal3=0&eventStart=2017-04-20T13%3A13%3A34.476Z&eventSearch=0&event1Id=260&event2Id=270), or to get the [**state** of the solar system](http://astro.met.no/astro/cgi-bin/state.pl?lat=59.9&lon=10.6&hgt=0&dtg=2017-04-26T11%3A57%3A32.000Z&dtg=2017-04-26T12%3A57%3A32.000Z) at given times.

More information:
* [astro-api **installation** on Ubuntu/Xenial documentation](installation)
* [astro-api `cgi-bin/event.pl` documentation](event)
* [astro-api `cgi-bin/state.pl` documentation](state)
* [**astro.met.no** notifications](notifications)
