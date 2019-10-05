# Source

http [geomag.colorado.edu](https://geomag.colorado.edu/emag3-ngdc-s-candidate-for-the-world-digital-magnetic-anomaly-map.html)

# Convert Commands

` gdal_translate WDMAM_NGDC_V1.1.xyz -of GTiff WDMAM_NGDC_V1.1.tif -a_srs WGS84 -co COMPRESS=DEFLATE -co PREDICTOR=3`