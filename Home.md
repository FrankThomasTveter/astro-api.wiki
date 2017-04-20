# **astro-api** standalone astronomical data service

This package contains setup instructions for installing and running the **astro-api** for yr.no on an Apache2 webserver on an Ubuntu Xenial server. The package contains the html/Javascript-pages for a webpage demonstration along with the perl cgi-bin scripts and fortran/perl/xs astro-library.

An online demonstration of the astro-api is available at [http://astro.met.no/astro](http://astro.met.no/astro)

The **astro-api** can be used in two ways, either to find astronomical events, like the next sunset, or to get the state of the solar system at a given time. For instance [this link](http://astro.met.no/astro/cgi-bin/event.pl?debug=1&eventVal1=59.93281694983385&eventVal2=10.6512451171875&eventVal3=0&eventStart=2017-04-20T13%3A13%3A34.476Z&eventSearch=0&event1Id=260&event2Id=270) gives the previous and next times of maximum/minimum lunar illumination.