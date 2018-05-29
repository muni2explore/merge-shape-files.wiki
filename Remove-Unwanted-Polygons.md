Welcome to the merge-shape-files wiki!

https://github.com/mbloch/mapshaper/issues/117
https://gis.stackexchange.com/questions/206170/how-to-merge-combine-files-in-mapshaper-using-combine-files-command

https://gis.stackexchange.com/questions/234129/how-to-restrict-mapshapers-dissolve-to-merge-only-certain-specified-features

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
```bash
-dissolve2 merged copy-fields 'ABBREV,ABBREV_LEN,ADM0_A3,ADM0_A3_IS,ADM0_A3_UN,ADM0_A3_US,ADM0_A3_WB,ADM0_DIF,ADMIN,BRK_A3,BRK_DIFF,BRK_GROUP,BRK_NAME,CONTINENT,ECONOMY,featurecla,FIPS_10_,FORMAL_EN,FORMAL_FR,GDP_MD_EST,GDP_YEAR,GEOU_DIF,GEOUNIT,GU_A3,HOMEPART,INCOME_GRP,ISO_A2,ISO_A3,ISO_A3_EH,ISO_N3,LABELRANK,LASTCENSUS,LEVEL,LONG_LEN,MAPCOLOR13,MAPCOLOR7,MAPCOLOR8,MAPCOLOR9,MAX_LABEL,MIN_LABEL,MIN_ZOOM,NAME,NAME_ALT,NAME_CIA,NAME_LEN,NAME_LON,NAME_SOR,NOTE_ADM,NOTE_BRK,POP_EST,POP_RANK,POP_YEAR,POSTAL,REGION_U,REGION_W,scaleran,SOV_A3 ,SOVEREIG,SU_A3,SU_DIF, SUBREGIO,SUBUNIT,TINY,TYPE,UN_A3,WB_A2,WB_A3,WIKIPEDI,WOE_ID,WOE_ID_E,WOE_NOTE'
```
Repeat same steps to dissolve polygons.






