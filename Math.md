The math behind this is relatively straightforward.  Essentially, we take our latitude, longitude, and altitude, and convert them to ECEF coordinates.  This gives us a cartesian position with the center of the earth at the origin.  Then, we define a plane through our first track point, our second track point, and the center of the earth.  From this plane, we can get our perpendicular offset to determine what track we are on.

[DMS to Decimal Lat Long Conversion](https://github.com/cessnageek/python-auto-guidance/wiki/DMS-to-Decimal-Lat-Long-Conversion)

[ECEF Conversion](https://github.com/cessnageek/python-auto-guidance/wiki/ECEF-Conversion)

[Distance Calculation: calcDist(x, y, z, v1, v2, v3)](https://github.com/cessnageek/python-auto-guidance/wiki/Distance-Calculation:-calcDist(x,-y,-z,-v1,-v2,-v3))

[Calculate Reference Plane: calcPlaneThroughOrigin(x1, y1, z1, x2, y2, z2)](https://github.com/cessnageek/python-auto-guidance/wiki/Calculate-Reference-Plane:-calcPlaneThroughOrigin(x1,-y1,-z1,-x2,-y2,-z2))

[Calculate Planar Velocity: calcVelocity(a, b, x1, y1, z1, x2, y2, z2, delT)](https://github.com/cessnageek/python-auto-guidance/wiki/Calculate-Planar-Velocity:-calcVelocity(a,-b,-x1,-y1,-z1,-x2,-y2,-z2,-delT))