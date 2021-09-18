ECEF stands for "Earth-Centered Earth-Fixed" coordinates.  [This](https://en.wikipedia.org/wiki/Geographic_coordinate_conversion) Wikipedia page gives more information on it.  Essentially, it boils down to four equations.

X = (N(lat) + h) * cos(lat) * cos(long)

Y = (N(lat) + h) * cos(lat) * sin(long)

Z = (b^2/a^2 * N(lat) + h) * sin(lat)

N(lat) = a / (sqrt(1 - e^2 sin^2(lat))

a is the semi-major axis.

b is the semi-minor axis.

e^2 = 1 - b^2/a^2

The height comes from the NMEA data.  The NMEA data provides an "altitude" variable and a "geoid separation" variable.  Then, height = alt + geoidSep.

**I am using the WGS84 ellipsoid for my semi-major and semi-minor axis data:**

a = 6378137

b = 6356752.3142

e = 0.0066943799901377997230156324803829
