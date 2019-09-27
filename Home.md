# topex.ucsd.edu

## Vertical Gravity Gradient Grid

grav_28.1.img

### Source
[topex.ucsd.edu](https://topex.ucsd.edu/grav_outreach/)

### Description
Our knowledge of the seafloor in large areas of inaccessible ocean come from maps of the Earth's gravity field derived using satellite altimetry. A new version of the global vertical gravity gradient (VGG) map, recently published in the journal 'Science', shows unprecedented detail, helping us map never-before-seen features in many regions.

### Convert-Commands
`gmt img2grd grav_28.1.img -R-180/180/-90/90 -Ggrav_28.1.grd -D -T1 -m1 -S1 -V`

`gdal_translate -a_srs EPSG:4326 -co compress=lzw grav_28.1.grd -of GTiff grav_28.1.tif`

`gdaldem color-relief grav_28.1.tif -co compress=lzw gravitiy.txt -of GTiff grav_28.1_colored.tif`

curv_28.1.img

### Source
[topex.ucsd.edu](https://topex.ucsd.edu/grav_outreach/)

### Description
Our knowledge of the seafloor in large areas of inaccessible ocean come from maps of the Earth's gravity field derived using satellite altimetry. A new version of the global vertical gravity gradient (VGG) map, recently published in the journal 'Science', shows unprecedented detail, helping us map never-before-seen features in many regions.

### Convert-Commands
`gmt img2grd curv_28.1.img -R-180/180/-90/90 -Gcurv_28.1.grd -D -T1 -m1 -S1 -V`

`gdal_translate -a_srs EPSG:4326 -co compress=lzw curv_28.1.grd -of GTiff curv_28.1.tif`

`gdaldem color-relief curv_28.1.tif -co compress=lzw gravitiy.txt -of GTiff curv_28.1_colored.tif`

