OpenStreetMap Explorer is a demo application featuring djeo's OpenStreetMap file parser and [CheckBox Tree](https://github.com/pjekel/cbtree) to represent map features hierarchically. Double click on any tree element zooms a map on the corresponding map feature.

By default the OpenStreetMap file with the center of Berlin is loaded. Please note that its size is 12 Mb.

You might consider to try a local version of the demo under your local web server. Please see [here](https://github.com/vvoovv/djeo/wiki/Python-Local-Web-Server) how easily setup a local web server if you don't have one. The demo is available for download [here](https://github.com/vvoovv/djeo-demos/downloads). Point your browser to _osm-explorer/djeo-demo/osm-explorer/osm-explorer.html_. All options described below are also applicable to the local version.

The demo can be viewed under the following links:
* [djeo engine](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=djeo)
* [Google Maps API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=gmaps)
* [Google Earth Javascript API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=ge)
* [Yandex Maps API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=ymaps)

### URL Options
Place url options after the _?_ symbol at the end of the URL like:

	?key=value 
if you specify only one option or

	?key1=value1&key2=value2
if you specify two or more options

#### djeoEngine
The _djeoEngine_ option sets an engine for the djeo library. Possible values are
* `djeoEngine=djeo` (native engine)
* `djeoEngine=gmaps` (Google Maps API)
* `djeoEngine=ge` (Google Earth API)
* `djeoEngine=ymaps` (Yandex Maps API)

#### data
The _data_ option sets a path to an OpenStreetMap file relative to _osm-explorer.html_. The following files are included to both online and local versions:
* `data=data/berlin.osm` (the default)
* `data=data/paris.osm`
* `data=data/sochi.osm` (the host of 2014 Olympic and Paralympic Winter Games)

It is possible to use other OpenStreetMap files with the local version. Download one from http://osm.org (_Export_ tab). Set the path to your file releative to _osm-explorer.html_ in the _data_ option.

#### locale
Labels for folders in the CheckBox tree can be displayed in one of the following languages: English, Russian, German. The application detects automatically the locale in your browser and uses appropriate labels for the tree. English labels are used by default. Map features in an OpenStreetMap file may have names in the arbitrary number of languages. If the name exists for the browser's locale, it is used as a tree label.
Use _locale_ option to set a specific locale, e.g.
* `locale=en`
* `locale=de`
* `locale=ru`


### Licenses
* Javascript code: The "New" BSD License or The Academic Free License, v. 2.1
* Map data © [OpenStreetMap](http://www.openstreetmap.org) contributors, [CC-BY-SA](http://creativecommons.org/licenses/by-sa/2.0/)
* Bitmap icons: Copyright© 2012, MapBox, LLC. All rights reserved. https://github.com/mapbox/maki/blob/gh-pages/LICENSE.txt