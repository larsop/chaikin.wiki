Welcome 

We use Chaikin smooth methods at nibio.no code together with Postgis Topology to clean up and simlify messy polygons from rasters that cotains gaps and and overlaps. 

We are running postgis 2.4 in production and we use a more complicated function than standard Chaikin. (https://postgis.net/docs/manual-dev/ST_ChaikinSmoothing.html is for 2.5 and in addition we needed a more complex version)


We started out by using Douglas Peucker, but that did not give us a acceptable result. 

Knut Bjørkelo at Nibio suggested that we should test Chaikins method in addition to Doughles Peucker. So we made this [chaikinSmoothLineSimple](https://github.com/larsop/chaikin/blob/master/src/chaikinSmoothLineSimple.sql) simple  function for postgis 2.4 and that worked quite well to remove spikes and we get nice smooth lines. 

The problems related to this simple method was that corner on big squares was cut and we added many unnecessary points, which we had to remove later. 

So we made this [chaikinSmoothLineComplex](https://github.com/larsop/chaikin/blob/master/src/chaikinSmoothLineComplex.sql)  where we used the angle between the line and the distance of the lines as a condition before do the chaikin method on the two involved lines. 

This gave us a much better result and it stops execute when all angle ar below given limit or no lines below max distance exists.  

The basic input is big vector datasets based on raster images and we do the following
- Smooth lines
- Snap lines together (Remove overlaps and gaps)

We use Postgis Topology as key technology in this process using topology.ST_ChangeEdgeGeom with the result from chaikinSmoothLineComplex and thats why we only implemented this for simple lines.

To handle big datasets (unlimited) we use https://github.com/larsop/content_balanced_grid .

This is an example of what the input looked like. We are still working on this process.
The nice thing about using psql code is that it is easy to change and easy to read and surprisingly fast.

A sample 
![Set of start polygons](https://github.com/larsop/chaikin/blob/master/images/input_02.png)
This is the result
![The result polygons](https://github.com/larsop/chaikin/blob/master/images/result_02.png)

A sample
![Set of start polygons](https://github.com/larsop/chaikin/blob/master/images/input_01.png)
This is the result
![The result polygons](https://github.com/larsop/chaikin/blob/master/images/result_01.png)