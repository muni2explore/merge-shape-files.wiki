Welcome to the merge-shape-files wiki!

https://github.com/mbloch/mapshaper/issues/117
https://gis.stackexchange.com/questions/206170/how-to-merge-combine-files-in-mapshaper-using-combine-files-command

### Files:
1. [CT Towns](https://github.com/muni2explore/merge-shape-files/blob/master/ct-towns.csv)
2. [CT Towns Merged](https://github.com/muni2explore/merge-shape-files/blob/master/ct-towns-m.csv)

Google spread sheet Pivot table

https://www.youtube.com/watch?v=Xxp9uQuGhy8

Google Spread Sheet VLookUp

https://www.datavizforall.org/spreadsheet/vlookup/

# China Version

## Step 1:
First combine both the shape **ne_10m_admin_0_countries.shp** and **ne_10m_admin_0_disputed_areas.shp** into one shape file.
## Step 2:
Then merged.shp file converted into GeoJSON file. Now upload that GeoJSON file in http://mapshaper.org/ site.

## Step 3: 
Export as CSV then find area which need to be merged. Then created new column in CSV file like this.

Use mapshaper join & dissolve functionality to merge the polygons.
```bash
-join dis.csv keys=BRK_A3,BRK_A3
-dissolve merged
```

BRK_A3 - B08,B09
BRK_A3 - B00,B06,B07,CHN
BRK_A3 - B05,IND

Finally Use **dissolve2** functionality. 
[dissolve2 (Experimental) Similar to -dissolve, but able to dissolve overlapping polygons as well as adjacent polygons.]

Repeat same steps to dissolve polygons.






