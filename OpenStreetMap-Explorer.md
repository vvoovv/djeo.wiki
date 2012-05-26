OpenStreetMap Explorer is a demo application featuring djeo's OpenStreetMap file parser and [CheckBox Tree](https://github.com/pjekel/cbtree) to represent map features hierarchically. Double click on any tree element zooms a map on the corresponding map feature.

By default the OpenStreetMap file with the center of Berlin is loaded. Please note that its size is 12 Mb.

You might consider to try a local version of the demo under your local web server. Please see [here](https://github.com/vvoovv/djeo/wiki/Python-Local-Web-Server) how to setup a local web server easily if you don't have one. The demo is available for download [here](https://github.com/vvoovv/djeo-demos/downloads). Point your browser to _osm-explorer/djeo-demo/osm-explorer/osm-explorer.html_. All options described below are also applicable to the local version.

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

### Customizing Look and Feel

#### Map Styling

Style for the application is defined in the file [style.js](https://github.com/vvoovv/djeo-demos/blob/master/osm-explorer/style.js). The file is referenced in the HTML file [osm-explorer.html](https://github.com/vvoovv/djeo-demos/blob/master/osm-explorer/osm-explorer.html) in a call to the _require_ function. The file is the second one in the array after _"djeo/parser/osm"_. If you want to change map style, we recommend you to start from _style.js_. Copy it to a different file and change the reference in the _require_ call accordingly.

Let's examine the file _style.js_. You can see _return_ javascript expression with an array of style rules. This array is supplied to a Map object during its creation under _style_ attribute. During style calculation interation through the array is performed for each map object starting from the array element with index _0_. Each subsequent style rule can overide and extend the styling attributes from the previous style block. A styling block is considered only if its _filter_ attribute is evaluated to _true_ for a map object under the question. If a styling block doesn't have the _filter_ attribute, it takes part in the style calculation anyway.

The content of the _filter_ attribute is self explaining. It is just a logical expression. Use _$_ symbol to access the value of an OpenStreetMap object attribute (e.g. _$highway_, _$landuse_).

The meaning of styling attributes (_filter_, _stroke_, _strokeWidth_, etc) is also self explaning. The attribute _size_ defines width and height of an image. In our example all images will have the size 24x24 pixels since the _size_ attribute is defined in the first style rule and is not overriden in the subsequent style rules.

A style rule may contain a _tooltip_ function. The function takes a feature javascript object as input parameter and returns the tooltip content as HTML string. Use feature's _get_ function to access the value of an OpenStreetMap object attribute inside the _tooltip_ function (e.g. _feature.get("name")_).

A style rule may also contain _guiIcon_ attribute. If set, it specifies an icon used in the checkbox tree to represent a map feature.

Finally, each style rule should have an _id_ attribute. The _id_ is used to build the checkbox tree. 


### Licenses
* Javascript code: The "New" BSD License or The Academic Free License, v. 2.1
* Map data © [OpenStreetMap](http://www.openstreetmap.org) contributors, [CC-BY-SA](http://creativecommons.org/licenses/by-sa/2.0/)
* Bitmap icons: Copyright© 2012, MapBox, LLC. All rights reserved. https://github.com/mapbox/maki/blob/gh-pages/LICENSE.txt