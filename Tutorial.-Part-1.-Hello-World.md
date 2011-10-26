### Install ###
* Download dojo 1.7 from http://download.dojotoolkit.org/ and unpack it
* Download the latest version of djeo from https://github.com/vvoovv/djeo/tarball/master and unpack it to the same directory where dojo, dijit, dojox reside. Rename the top level directory vvoovv-djeo-xxxxxxx to djeo. At the end you should get 4 directories at the same level: dojo, dijit, dojox, djeo.

### Hello world ###
Let's start from a simple code sample to explain the basic djeo concepts.

Place a file with the code sample in a directory next to dojo, dijit, dojox, djeo directories. Let's give the name "djeo-tutorial" to that directory. Let's give the name helloworld.html to the file.
	
	<html>
	<head>
	<meta http-equiv="Content-type" content="text/html;charset=UTF-8">
	
	<link rel="stylesheet" href="../dijit/themes/claro/claro.css"/>
	
	<!-- uncomment it if you plan to use Google Maps
	<script src="http://maps.googleapis.com/maps/api/js?sensor=false"></script>
	-->
	<!-- uncomment it if you plan to use Google Earth browser plugin and copy your own key; apply for a key at http://code.google.com/apis/maps/signup.html
	<script src="https://www.google.com/jsapi?key=ABQIAAAA-DMAtggvLwlIYlUJiASaAxRQnCpeV9jusWIeBw0POFqU6SItGxRWZhddpS8pIkVUd2fDQhzwPUWmMA"></script>
	-->
	<!-- uncomment it if you plan to use Yandex Maps and copy your own key; apply for a key at http://api.yandex.ru/maps/form.xml
	<script src="http://api-maps.yandex.ru/1.1/index.xml?key=AMOPgE4BAAAA9Y-BUwMAonjZ5NBRJDj54c-cDVPzQcYlLNAAAAAAAAAAAACPSuKS9WyCiMuXm9An1ZKCx5Pk-A=="></script>
	-->
	
	<!--
	Supported mapping engines (replace the value for djeoEngine parameter)
	djeo native mapping engine - djeoEngine:'djeo'
	Google Maps API - djeoEngine:'gmaps'
	Google Earth API - djeoEngine:'ge'
	Yandex Maps API - djeoEngine:'ymaps'
	-->
	<script src="../dojo/dojo.js" data-dojo-config="djeoEngine:'djeo', paths:{djeo:'../djeo'}"></script>
	
	<script>
	// always include the next line if you plan to use Google Earth browser plugin
	if (dojo.config.djeoEngine=="ge") dojo.require("djeo.ge.Engine");
	
	dojo.require("djeo.Map");
	dojo.require("djeo.control.Navigation");
	dojo.require("djeo.control.Highlight");
	dojo.require("djeo.control.Tooltip");
	
	var features = [
		{
			name: "Bermuda triangle",
			type: "Polygon",
			coords: [ [ [-64.89,32.24], [-80.15,25.7], [-66.07,18.46], [-64.89,32.24] ] ],
			style: {
				fill: "lime",
				fillOpacity: 0.6,
				stroke: "green",
				strokeWidth: 3
			}
		},
		{
			name: "Paris-London railway",
			type: "LineString",
			coords: [ [2.36,48.88], [3.08,50.64], [1.81,50.90], [0.87,51.14], [-0.13,51.53] ],
			style: {
				stroke: "red",
				strokeWidth: 2
			}
		},
		{
			name: "Hello world!",
			type: "Point",
			coords: [-30, 30],
			style: {
				size: [49, 60],
				img: "http://vvoovv.github.com/ship.png"
			}
		}
	];
	
	dojo.ready(function(){
		var map = new djeo.Map("map", {
			features: features
		});
		map.ready(function(){
			new djeo.control.Navigation(map);
			new djeo.control.Highlight(map);
			new djeo.control.Tooltip(map);
		});
	});
	</script>
	
	</head>
	
	<body class="claro">
	
	<div id="map" style="width:800px;height:400px;"></div>
	
	</body>
	</html>

We assume that you placed the directories dojo, dijit, dojox, djeo and djeo-tutorial somewhere inside your test webserver file tree. Now open our file helloworld.html in a web browser. You should see something like this:

![Hellow World tutorial with djeo native engine](http://vvoovv.github.com/djeo-tutorial/images/helloworld_djeo.png)

Try to drag the map, zoom in and zoom out with the mouse wheel. Hover the mouse over Bermuda triangle, Paris-London railway and the image with a boat. You should see highlighting effect and a tooltip.

You probably expected to see a road map or satellite imagery under those map objects. Bitmap tiles for dejo native engine are under development right now. However bitmap tiles are naturally supported by Google Maps API. It is also the right moment to demonstrate the key feature of djeo library - the same application code works for different mapping engines. Let's start from Google Maps API. Uncomment the line

	<script src="http://maps.googleapis.com/maps/api/js?sensor=false"></script>
And change the value of djeoEngine parameter to 'gmaps' in the line

	<script src="../dojo/dojo.js" data-dojo-config="djeoEngine:'gmaps', paths:{djeo:'../djeo'}"></script>
Now reload the file helloworld.html in the browser and see something similar to the screenshot:

![Hellow World tutorial with djeo native engine](http://vvoovv.github.com/djeo-tutorial/images/helloworld_gmaps.png)

Again, test map navigation with dragging and zooming, hover the mouse over Bermuda triangle, Paris-London railway and the image with a boat. You should see the same kind of highlighting effect you have just experienced with the djeo native engine. However the tooltip does not appear when you hover the mouse over the map features. Google Maps API does not support tooltip "natively". That is why you do not see the tooltip.

Now let's see how our "Hello World" application works under Google Earth Javascript Earth API. You need to install Google Earth desktop program to enjoy Google Earth in your browser. Uncomment the line

	<script src="https://www.google.com/jsapi?key=ABQIAAAA-DMAtggvLwlIYlUJiASaAxRQnCpeV9jusWIeBw0POFqU6SItGxRWZhddpS8pIkVUd2fDQhzwPUWmMA"></script>
And change the value of djeoEngine parameter to 'ge' in the line

	<script src="../dojo/dojo.js" data-dojo-config="djeoEngine:'ge', paths:{djeo:'../djeo'}"></script>
If you run your test webserver under localhost, you do not need to apply for a key. Otherwise (also for your production server) you should obtain a key at http://code.google.com/apis/maps/signup.html and replace the key after _https://www.google.com/jsapi?key=_. Yes, you do not need a key for Google Maps API, but you do need a key for Google Earth Javascript API. Reload the file helloworld.html in the browser and see Earth with our map features like in the screenshot:

![Hellow World tutorial with djeo native engine](http://vvoovv.github.com/djeo-tutorial/images/helloworld_ge.png)

Test that navigation and highlighting effect works the same way as for the native djeo engine and Google Maps API.

If you can read Russian try that you get similar result with Yandex Maps API (_djeoEngine:'ymaps'_).

We have just seen that the same application code runs under both djeo native engine and Google Maps API, Google Earth API, Yandex Maps API. Now is the time to study our application code itself. It is worth mentioning that djeo library is based on [Dojo Toolkit](http://dojotoolkit.org/). So you will often encounter the words _dojo_ and _dijit_ in function calls or file names. Dijit means "dojo widget"; it refers to GUI part of the  So you will often encounter the words _dojo_ and _dijit_ in function calls or file names. Dijit means "dojo widget"; it refers to GUI part of the [Dojo Toolkit](http://dojotoolkit.org/).

In the line

	<link rel="stylesheet" href="../dijit/themes/claro/claro.css"/>
we load css styles used by the tooltip appeared with djeo native engine and other dojo GUI components. Dijit contains a number of css themes that define consistent "look and feel" for different GUI components. _claro_ is the name of the most popular dijit theme.

Next, we load javascript for external mapping APIs. Uncomment those _<script>_ tags if you plan to build your application atop the related mapping API.

Now consider the line

	<script src="../dojo/dojo.js" data-dojo-config="djeoEngine:'djeo', paths:{djeo:'../djeo'}"></script>
We load the file _../dojo/dojo.js_ that comprises [Dojo Toolkit](http://dojotoolkit.org/) basic javascript code. If the path to your application is changed, you need to update the path to _dojo/dojo.js_ accordingly. Then we specify which mapping engine we are going to use in the application by setting the value for _djeoEngine_ attribute. At the moment the possible values for it are: _'djeo'_ for djeo native engine, _'gmaps'_ for Google Maps API, _'ge'_ for Google Earth Javascript API, _'ymaps'_ for Yandex Maps API. Finally, in the _paths_ we define where _djeo_ directory is located with respect to the _dojo/dojo.js_ file. You do not need to change this parameter.

Now we are ready to dive into our actual application code.

The line

	if (dojo.config.djeoEngine=="ge") dojo.require("djeo.ge.Engine");
is important if you plane to base your application on Google Earth Javascript API. If _djeoEngine_ attribute was set above to _'ge'_ then related javascript code defined in the module _djeo.ge.Engine_ is loaded. This code performs some initialization required for correct work of Google Earth browser plugin. More about modules and _dojo.require_ in a moment.

Next we have:

	dojo.require("djeo.Map");
	dojo.require("djeo.control.Navigation");
	dojo.require("djeo.control.Highlight");
	dojo.require("djeo.control.Tooltip");

 If your application code gets large it makes sense to split the code into a number of files (or modules). Each module is responsible for some functionality and can be reused in other applications. The function _dojo.require_ enables you to request a specific module that is actually needed in your application. If do not request the module via _dojo.require_ call its code is not loaded. This is important to remember when you develop applications with djeo library. You always have to request _djeo.Map_ module via the call:

	dojo.require("djeo.Map");
It is easy to guess that module _djeo.control.Navigation_ is responsible for map navigation, _djeo.control.Highlight_ is responsible for highlighting effect when you hover the mouse over a map feature, _djeo.control.Tooltip_ is for the tooltip that displays a hint about the map feature.