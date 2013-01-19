### Mercedes 1904 Race Demo: Vehicle Tracking Simulation

<img src="http://djeo.github.com/pics/race-ge.jpg" alt="Google Earth Javascript API engine">
<img src="http://djeo.github.com/pics/race-leaflet.jpg" alt="Leaflet Library engine">

20 Mercedes 1904 cars participate in a infinite race. 3D car models are used for Google Earth Javascript API.

* [Leaflet](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=leaflet)
* [Google Earth Javascript API](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=ge)
* [Google Maps API](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=gmaps)
* [Yandex Maps API](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=ymaps)
* [ArcGIS API for JavaScript](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=esri)
* [djeo native engine](http://vvoovv.github.com/race/djeo-demos/race/race.html?djeoEngine=djeo)

Leaflet, Google Maps API, Yandex Maps API do not support icon orientation out of the box. It is simulated via pre-generated sprites. Google Maps API and Yandex Maps API can handle a single image with 360 icon orientations. 360 images each for a specific icon orientation are used to simulate icon orientation in Leaflet.

Use python scripts _make_sprites.py_ or _rotate_icon.py_ from https://github.com/vvoovv/djeo-utils to generate sprites. _make_sprites.py_ generates a single image with 360 icon orientations. _rotate_icon.py_ generates 360 images each for a specific icon orientation. Install PIL python library from http://www.pythonware.com/products/pil/ to run the scripts.