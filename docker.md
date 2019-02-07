# astro-api Docker installation documentation

[Docker](https://en.wikipedia.org/wiki/Docker_(software)) is a convenient framework for the installation of `astro-api`.

## Plain `Docker` installation

The plain `Docker` installation files were provided by the [yr.no](http://yr.no)-team. 

      https://github.com/FrankThomasTveter/astro-api/blob/master/Dockerfile-app
      https://github.com/FrankThomasTveter/astro-api/blob/master/Dockerfile-base

This `astro-api` installation did not meet the high performance requirements of the `yr.no` team.

## Installation using `CapRover` deployment platform (`ubuntu`)

The [CapRover](http://www.CapRover.com) deployment platform is the **preferred** way to install `astro-api` on `ubuntu` using `Docker`.

The `CapRover` `Docker` files were provided by the [meteograms.com](http://meteograms.com)-team. 

      https://github.com/FrankThomasTveter/astro-api/blob/master/captain-apache2.conf
      https://github.com/FrankThomasTveter/astro-api/blob/master/captain-definition
      https://github.com/FrankThomasTveter/astro-api/blob/master/Dockerfile-captain

This `astro-api` installation has been tested on a cloud `ubuntu` server where it achieved comparable performance to the [astro.met.no](http://astro.met.no/astro) demonstration server.
