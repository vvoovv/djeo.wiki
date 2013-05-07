## Dojo Toolkit version
You will need Dojo Toolkit 1.8.3 to run your applications against all supported engines. This limitation comes from the fact that the current version (3.4) of ArcGIS API for JavaScript is based on Dojo Toolkit 1.8.3. If you are not interested in running djeo on ArcGIS API for JavaScript, you can try to use the latest Dojo Toolkit version.

## Installation
To develop applications with the djeo library with all supported engines you are supposed to install the following repos:
* [`djeo`](https://github.com/vvoovv/djeo)
* [`dojo`](https://github.com/dojo/dojo/tree/1.8.3)
* [`dijit`](https://github.com/dojo/dijit/tree/1.8.3)
* [`djeo-leaflet`](https://github.com/vvoovv/djeo-leaflet) (optional, Leaflet)
* [`djeo-gmaps`](https://github.com/vvoovv/djeo-gmaps) (optional, Google Maps API)
* [`djeo-ge`](https://github.com/vvoovv/djeo-ge) (optional, Google Earth Javascript API)
* [`djeo-esri`](https://github.com/vvoovv/djeo-esri) (optional, ArcGIS API for JavaScript)
* [`djeo-ymaps`](https://github.com/vvoovv/djeo-ymaps) (optional, Yandex Maps API)
* [`dojox`](https://github.com/dojo/dojox/tree/1.8.3) (optional, used by ArcGIS API for JavaScript engine; only dojox/gfx module is needed)
* [`xstyle`](https://github.com/kriszyp/xstyle/tree/v0.0.5) (optional, used by Leaflet engine)
* [`tiles`](https://github.com/vvoovv/tiles) (optional, used by djeo native engine)
* [`util`](https://github.com/dojo/util/tree/1.8.3) (used to create builds)

Arrange all items as siblings, resulting in a directory structure as in the bullet list above.

To try demo applications you will need additionally the following repos:
* [`djeo-demos`](https://github.com/vvoovv/djeo-demos)
* [`dgrid`](https://github.com/SitePen/dgrid/tree/v0.3.4)
* [`put-selector`](https://github.com/kriszyp/put-selector/tree/v0.3.2)
* [`xstyle`](https://github.com/kriszyp/xstyle/tree/v0.0.5)
* [`cbtree`](https://github.com/pjekel/cbtree/tree/v0.9.1)
* [`djeo-ui`](https://github.com/vvoovv/djeo-ui)
* [`djeo-jenks`](https://github.com/vvoovv/djeo-jenks)
* [`djeo-colorbrewer`](https://github.com/vvoovv/djeo-colorbrewer)

## Creating a customized build
You are advised to study the ["Creating Builds"](http://dojotoolkit.org/documentation/tutorials/1.8/build/) tutorial about Dojo's build system.
Edit the djeo build profile [djeo/djeo.profile.js](https://github.com/vvoovv/djeo/blob/master/djeo.profile.js) and djeo config [djeo/config.js](https://github.com/vvoovv/djeo/blob/master/config.js) in accordance with your needs and create your customized build.