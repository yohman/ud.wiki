## 1. Make a map in Carto

To add a new layer, you must first author a new map in Carto. Here is an example of how to add the following map to the maproom:
<img src="https://raw.githubusercontent.com/yohman/ud/master/images/ud%20map.png" width=600>

Commercial Gentrification (1990-2013)
* [https://uducla.carto.com/builder/c1304294-58ce-4ab7-87d1-d62e5b89e2c7/embed](https://uducla.carto.com/builder/c1304294-58ce-4ab7-87d1-d62e5b89e2c7/embed)

## 2. Map ID

<img src="https://raw.githubusercontent.com/yohman/ud/master/images/ud%20map%20id.png">

Take a note of the Map ID. This is not readily available to you, it is part of the URL when you author the map. For this example map the map ID is:

`c1304294-58ce-4ab7-87d1-d62e5b89e2c7`

## 3. Enable POPUP HOVER
<img src="https://raw.githubusercontent.com/yohman/ud/master/images/ud%20hover.png">

This may seem counter-intuitive, but in order to make the map show up, do the following:
1. In the Carto Builder, table of contents, click on the layer you are adding
1. Click on the tab "POP-UP"
1. Click on "HOVER"
1. Choose a style (doesn't matter which)
1. Click on "ALL" to select all the parameters

Then, republish the map.


## 4. Edit index.html
The new layer must be added to the drop down menu. Scroll down to about line 88, and decide where you want to add this layer. Here we add the new layer to the bottom of the drop down list:

    <li><a href="#" title="CommercialGentrification_1990_2013" class="CommercialGentrification_1990_2013">Commercial Gentrification (1990-2013)</a></li>

The **title** and **class** parameters are the same and should not contain any spaces. We will use this parameter to access this later using javascript.

## 5. Edit js/ud.js
Define the new layer. Around line 53, add the following line:

    UD.CommercialGentrification_1990_2013 = "https://uducla.cartodb.com/api/v2/viz/c1304294-58ce-4ab7-87d1-d62e5b89e2c7/viz.json";

