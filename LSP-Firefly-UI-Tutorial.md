## LSP Firefly (User Interface) Tutorial

<br/>

The following describes some basic examples of using the Firefly User Interface of the LSST Science Platform to discover and access data from various sources.

To start, point your browser to: http://192.41.108.30/firefly/suit/
<br/>
The first page that you should see is the "TAP Searches" page, which will be described below.
<br/><br/>

### TAP Searches <br/>
Fill out the first input "TAP Service" with a URL for the TAP service that you want to query. For this example let's use the WSA TAP service:<br/> http://tap.roe.ac.uk/wsa <br/><br/> 
Once filled, hit "Enter" and the service should then fetch all the relevant metadata for that service, including Tables & Columns. 

![](https://github.com/stvoutsin/lsp-uk/blob/stvoutsin-patch-1/Screenshot1.png)

We can navigate through the dropdowns for this metadata to discover names and descriptions for the data available through this TAP Service. <br/><br/> The second input is the "Select Query Type" input, where you can either set constraints for a Single Table, or we can enter Freeform SQL. <br/> For this example let's manually write a query, to access some data from the "UKIDSSDR9PLUS" table. <br/> Click the "Adql" Radio button, after which you should see a metadata tree, and a text input box, where we can enter a query to access any of these tables. <br/> Enter the following query and hit the "Search" button on the bottom left of the screen: <br/><br/>
`select top 1000 * from UKIDSSDR9PLUS.lasSource where ra>180 and ra<230 and dec >0 order by ra`

![](https://github.com/stvoutsin/lsp-uk/blob/stvoutsin-patch-1/Screenshot3.png)

<br/> <br/> This should now open a new tab, where the results will be shown as a table, as well as a plot.
There are a number of options for further navigating through this data: <br/> 
* In the table you can go through each page using the arrows, filter columns using a keyword search, export the data etc.
* In the plot view you can select points, zoom in and out, export the points, add new charts like Histograms and Heatmaps. These views are connected, so that selecting points in the plot will highlight the points in the Scatterplot.
<br/><br/>
![](https://github.com/stvoutsin/lsp-uk/blob/stvoutsin-patch-1/Screenshot2.png)


### External Images 
If you click the "External Images" link, you will be taken to a form where you can select images through various sources. This includes selecting standalone Fits images, or using Hips Services to create a Hierarchical view of of an Image survey that you can pan through, and zoom in and out to different resolutions. <br/> For this example we can use a Hips Survey at ROE named "UHSDR1_PIX".
<br/><br/> 
* Set the "Choose Image Type" option to "View Hips Images".
* Set the image source to "URL" 
* Set the name or position of an object (i.e. "m81"). 
* Finally, set the "URL" to http://surveys.roe.ac.uk/hips71/UHS/UHSDR1_PIX.
<br/>

![](https://github.com/stvoutsin/lsp-uk/blob/stvoutsin-patch-1/Screenshot5.png)

Hit the "Search" button, which should then open the Image viewer as another widget, alongside the Table and plot views from the previous step.
![](https://github.com/stvoutsin/lsp-uk/blob/stvoutsin-patch-1/Screenshot4.png)

<br/>
In this view you can pan though the survey, or use the options at the top of the widget to do various tasks including: Zoom in/out, Select an area, save view as image, manipulate the display and others.

<br/>

### Other Options

There are some other options available through the Firefly interface which won't be covered in this tutorial such as: Uploading a Table, using the "Legacy PDAC" interface, and accessing "External Catalogues", all of which are various ways of accessing data and visualizing them though Firefly.






