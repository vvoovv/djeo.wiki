<img src="http://djeo.github.com/pics/osm-leaflet.jpg" alt="Leaflet Library engine">
<img src="http://djeo.github.com/pics/osm-ge.jpg" alt="Google Earth Javascript API engine">

OpenStreetMap Explorer is a demo application featuring OpenStreetMap file parser of the [djeo](http://djeo.org) library and [CheckBox Tree](https://github.com/pjekel/cbtree) to represent map features hierarchically. Double click on any tree element zooms a map on the corresponding map feature.

By default the OpenStreetMap file with the center of Berlin is loaded. Please note that its size is 12 Mb.

You might consider to try a local version of the demo under your local web server. Please see [here](https://github.com/vvoovv/djeo/wiki/Python-Local-Web-Server) how to setup a local web server easily if you don't have one. The demo is available for download [here](https://www.dropbox.com/sh/3lktgbdryzcksn3/o3WVldu0rx). Point your browser to _osm-explorer/djeo-demo/osm-explorer/osm-explorer.html_. All options described below are also applicable to the local version.

The demo can be viewed under the following links:
* [Leaflet](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=leaflet)
* [Google Maps API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=gmaps)
* [Google Earth Javascript API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=ge)
* [ArcGIS API for JavaScript](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=esri)
* [Yandex Maps API](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=ymaps)
* [djeo native engine](http://vvoovv.github.com/osm-explorer/djeo-demos/osm-explorer/osm-explorer.html?djeoEngine=djeo)

### URL Options
Place url options after the _?_ symbol at the end of the URL like:

	?key=value 
if you specify only one option or

	?key1=value1&key2=value2
if you specify two or more options

#### djeoEngine
The _djeoEngine_ option sets an engine for the djeo library. Possible values are
* `djeoEngine=leaflet` (Leaflet)
* `djeoEngine=gmaps` (Google Maps API)
* `djeoEngine=ge` (Google Earth API)
* `djeoEngine=ymaps` (Yandex Maps API)

#### data
The _data_ option sets a path to an OpenStreetMap file relative to _osm-explorer.html_. The following files are included to both online and local versions:
* `data=data/berlin.osm` (the default)
* `data=data/paris.osm`
* `data=data/sochi.osm` (the host of 2014 Olympic and Paralympic Winter Games)

It is possible to use other OpenStreetMap files with the local version. Download one from http://osm.org (_Export_ tab). Set the path to your file relative to _osm-explorer.html_ in the _data_ option.

#### locale
Labels for folders in the CheckBox tree can be displayed in one of the following languages: English, Russian, German. The application detects automatically the locale in your browser and uses appropriate labels for the tree. English labels are used by default. Map features in an OpenStreetMap file may have names in the arbitrary number of languages. If the name exists for the browser's locale, it is used as a tree label.
Use _locale_ option to set a specific locale, e.g.
* `locale=en`
* `locale=de`
* `locale=ru`

### Customizing Look and Feel

#### Map Styling

Style for the application is defined in the file [style.js](https://github.com/vvoovv/djeo-demos/blob/master/osm-explorer/style.js). The file is referenced in the HTML file [osm-explorer.html](https://github.com/vvoovv/djeo-demos/blob/master/osm-explorer/osm-explorer.html) in the call to the _require_ function. The file is the second one in the array after _"djeo/parser/osm"_. If you want to change map style, we recommend you to start from _style.js_. Copy it to a different file and change the reference in the _require_ call accordingly.

Let's examine the file _style.js_. You can see the _return_ javascript expression with an array of style rules. This array is supplied to a Map object during its creation under the _style_ attribute. During the style calculation interation through the array is performed for each map object starting from the array element with index _0_. Each subsequent style rule can overide and extend the styling attributes from the previous style rule. A style rule is considered only if its _filter_ attribute is evaluated to _true_ for a map object under the question. If a style rule doesn't have the _filter_ attribute, it takes part in the style calculation anyway.

The content of the _filter_ attribute is self explaining. It is just a logical expression. Use _$_ symbol to access the value of an OpenStreetMap object attribute (e.g. _$highway_, _$landuse_).

The meaning of styling attributes (_filter_, _stroke_, _strokeWidth_, etc) is also self explaning. The attribute _size_ defines width and height of an image. In our example all images will have the size 24x24 pixels since the _size_ attribute is defined in the first style rule and is not overriden in the subsequent style rules.

A style rule may contain a _tooltip_ function. The function takes a _feature_ javascript object as input parameter and returns the tooltip content as HTML string. Use _feature_'s _get_ function to access the value of an OpenStreetMap object attribute inside the _tooltip_ function (e.g. _feature.get("name")_).

A style rule may also contain _guiIcon_ attribute. If set, it specifies an icon used in the checkbox tree to represent a map feature.

Finally, each style rule should have an _id_ attribute. It is used to build the checkbox tree (see below). 

#### The Content of the Checkbox Tree

The content of the checkbox tree is specified in a special javascript array. Its default version is located in the file [djeo/parser/osm/_defaultFeatureTree.js](https://github.com/vvoovv/djeo/blob/master/parser/osm/_defaultFeatureTree.js). If you want to supply your own tree definition, add the attribute _featureTree_ on the following line of the file [osm-explorer.html](https://github.com/vvoovv/djeo-demos/blob/master/osm-explorer/osm-explorer.html):

	features: osm.parseFromUrl(hrefParams.data ? hrefParams.data : "data/berlin.osm", {featureTree: youTreeDefinition, style: style}),

Let's examine the default checkbox tree definition array. Each javascript object in the array defines a specific folder of the tree. Use the attribute _features_ to start a new branch of folders. The attribute _name_ sets the default label for a folder. The default label is used when a name for the desired locale is not available. To provide the name for a specific locale, use attributes like in the following examples: _"name:ru"_, _"name:de"_. Finally, please pay your attention to the attribute _sid_ which stand for "style id". It refers to the _filter_ in the style rule with _id_ equal to the _sid_ (see above). If the filter is evaluated to _true_ for a map object under the question, that map object will go to the folder with _sid_ equal to the _id_ of the style rule. If a folder definition does not contain the _sid_ attribute, it will not contain any map object. It may contain only subfolders. If a folder definition does contain the _sid_ attribute, there must the corresponding style rule with a _filter_ and with _id_ equal to the _sid_.

### Licenses
* Javascript code: The "New" BSD License or The Academic Free License, v. 2.1
* Map data © [OpenStreetMap](http://www.openstreetmap.org) contributors, [CC-BY-SA](http://creativecommons.org/licenses/by-sa/2.0/)
* Bitmap icons: Copyright© 2012, MapBox, LLC. All rights reserved. https://github.com/mapbox/maki/blob/gh-pages/LICENSE.txt