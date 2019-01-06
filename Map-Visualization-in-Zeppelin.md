# January 06 2019

Visualization tools are getting matured in Zeppelin and we can have Helium extensions to extend our visualizations for various scenarios. I wanted to get some visualization on Zeppelin on maps and show data points plot for various algorithms we were using in our Data Analytics scripts. I was using pyspark for analytics and wanted to quickly see results of algorithm by plotting maps on zeppelin. I see Zeppelin implicitly support angular interpreter, so there are two ways to visualize data using Leaflet maps

1. Use Javascript code to manually plot graph
2. Use Helium Leaflet map Plugin 

In Zeppelin 0.8, Helium supports extensions registry and we can select Leaflet from Visualization section. 


![Zeppelin Helium screen](20190106/writing_visualization_helium_menu.png)


This provides with nice UI in visualization section and we can select points to be shown on map using settings and we are done. This is the most simple and straight way but comes with limitation that we can only show points with bookmark sign on map, in case we need to see more granular details by plotting specific shapes such as circle, rectangle etc. then we need to use a little crude way in which the Angular code can be used to show maps and we can pass data between pyspark and Angular using Zeppelin Context.

Below code shows how the zeppelin can be used to show points and other shapes on leaflet graph. The key factor here is to pass data between pyspark and Angular interpreter. 

