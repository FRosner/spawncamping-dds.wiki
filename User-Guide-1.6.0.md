# User Guide for DDS 1.6.0

## Importing DDS

In order to use DDS in your Spark shell, you need to add it to your classpath and import the DDS core functions. Depending on the Scala version your Spark is compiled in, select the correct jar. Assuming your Spark is built with 2.10, start your Spark shell with the following parameter and import the core functionality:

```sh
spark-shell --jars spawncamping-dds-1.6.0_2.10.jar
```

```scala
import de.frosner.dds.core.DDS._
```

## The Web UI

DDS comes with a lightweight web server that serves the results and charts to your browser. It pushes JSON objects to the JavaScript front-end that will then display them using HTML, CSS and SVG. The server needs to be started once after the Spark shell has loaded. It can be used for the entire session. However, you can stop and restart it as often as you like. 

Note that a visualization is served only once. So currently only one browser window is able to consume the result (the one that asks quickest). However, if you want the current visualization not to be refreshed, there is a small ![lock](https://cloud.githubusercontent.com/assets/3427394/6756688/d32a842e-cf2b-11e4-9c3c-7c4ca9fa5e6f.png) icon in the top right corner of the screen. Clicking this icon will prevent the front-end from talking to the back-end. This allows to have multiple visualizations open at once.

You can change the visualization title in the top left corner to save it for later reference or show it to your colleagues.

### Starting the server

The server can be started by calling the `start()` function in the Spark shell. You can also specify the interface and port the server should listen to. To start the server listening to 192.168.0.5:8081, execute the following command:
```scala
start("192.168.0.5