you can find the GIS data for the city of Blacksburg here: http://www.gis.lib.vt.edu/gis_data/Blacksburg/GISPage.html

data is in the [State Plane Coordinate System](http://en.wikipedia.org/wiki/State_Plane_Coordinate_System), and uses the 'Virginia South' reference frame, (#4502), and I believe in US Survey Feet

Useful python libraries:
* [pyshp](https://github.com/GeospatialPython/pyshp) - read shape files
* [pyproj](https://pypi.python.org/pypi/pyproj/1.9.0) - convert between coordinate systems