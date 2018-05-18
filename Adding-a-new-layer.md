To add a new layer, you must first author a new map in Carto. Here is an example of how to add the following map to the maproom:

Commercial Gentrification (1990-2013)
* [https://uducla.carto.com/builder/c1304294-58ce-4ab7-87d1-d62e5b89e2c7/embed](https://uducla.carto.com/builder/c1304294-58ce-4ab7-87d1-d62e5b89e2c7/embed)

## Edit index.html
First, the new layer must be added to the drop down menu. Scroll down to about line 88, and decide where you want to add this layer. Here we add the new layer to the bottom of the drop down list:

    <li><a href="#" title="CommercialGentrification_1990_2013" class="CommercialGentrification_1990_2013">Commercial Gentrification (1990-2013)</a></li>

The title and class parameters are the same and should not contain any spaces. We will use this parameter to access this later using javascript.

## Edit js/ud.js
First, define the new layer. Around line 53, add the following line:

    UD.ChangeInSection8HH_2000_2015 = "https://uducla.cartodb.com/api/v2/viz/4fe8449c-e338-4299-8627-d978b1d9c734/viz.json";
