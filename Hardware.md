# Hardware list:

## RTK GPS: https://www.sparkfun.com/products/16481
This GPS provides ~centimeter level precision when combined with an RTK correction signal.  The RTK correction signal comes through a hotspot on my cellphone and is sent to the GPS module over a FTDI Basic Breakout board.

## FTDI Basic Breakout: https://www.sparkfun.com/products/9873
This board provides the RTCM correction signal to the GPS.  It is not strictly necessary, because I could provide the correction signal over the main USB interface.  However, having two COM ports reduces the need for multithreading and additional complexity.  It might be nice to remove it from the equation someday, but for now, it is working just fine.

## GPS Antenna: https://www.sparkfun.com/products/14986
This is a cheapie GPS antenna that I have had good results with.  I know Ublox makes an antenna as well that is supposed to be better, but I have had no issues with this one.  If I wanted to pick up other constellations reliably, such as Galileo, I might have gone for the more expensive Ublox antenna.

## 3D Printed Enclosure:
I am not very happy with iteration 1, so when I print a better enclosure, I'll put it here.