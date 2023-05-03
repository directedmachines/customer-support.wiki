# Site generation
1. Log into fleet management dashboard
2. Copy existing site and rename. Note the unique siteId. 
3. Drag the site to the proper GPS location of the new site
4. Update the `siteId` field on all robots to be associated with the site

# Creating a site overlay 
Overlays provide additional context to remote operators and can replace outdated or low-resolution satellite images. Below are instructions on how to create these overlays. 

**Be cautious with overlays, especially with sites that do not have GPS data. Small distortions can lead to large differences between what is shown on the overlay and the actual GPS location.**


## Image overlay
See examples of google maps image overlays here: [Custom Overlays](https://developers.google.com/maps/documentation/javascript/customoverlays)
Image overlays are positioned on a map using a boundary defined by four numbers:
1. The latitude + longitude of the south-west corner of the image
2. The latitude + longitude of the north-east corner of the image

The image can be stored locally on robots, or on public URLs. 

### Generating image from PDF
1. Ensure the PDF image is to scale 
2. Open the PDF with an image editing program (the following instructions assume you are using [GNU Image Manipulation Program (GIMP)](https://www.gimp.org/)
3. An "Import from PDF" screen should pop up, leave the Width/Height as default, set the Resolution to 300 dpi
4. Use the crop tool (`shift + c`) to crop the image to show only the overlay you want. Ensure the edges of the cropped image have distinct features that can be lined up with the satellite image or a survey point (we can use our robots in RTK mode to get gps coordinates if necessary)
5. If you want a transparent image, navigate to Select -> By Color (`Shift+O`), select the background color you wish to remove, and press delete.
6. Go to File -> Export As... (`Shift+Ctrl+E`) and save the image as a png (to preserve transparency) with a random name (on linux computers can use uuidgen to generate something like `abb9498f-2b67-4fbc-bba8-4f88be6d8b8f.png`)
7. Upload the image to the AWS image folder `s3://retail-ui-media/images/`
8. Go to Google Maps and right click on the map features that are correlated with the overlay image and copy the coordinates. Continue until you have properly defined the south-west and north-east corners of the image with lat/lon values. 

### Generating image from satellite source
Different satellite image providers can provide a large image with the 2x pairs of lat/long values that define the boundaries or tiled images with individual lat/long boundaries to allow visualization of the images.
Ensure the image is compatible with the projection used by Google so it aligns with GPS

## KML overlay (NOT SUPPORTED)
This feature is not currently supported by the UI. Here is an example that shows how to [Display KML files using the Google Maps API](https://developers.google.com/maps/documentation/javascript/kml). 
One drawback is these KML files have to be on public URLs. 

Other KML parsers can be used that can use local KML files such as [geocodezip](https://github.com/geocodezip/geoxml3)


## GeoJSON overlay (NOT SUPPORTED)
This feature is not currently supported by the UI. An example of displaying GeoJSON data is here: [Drag and Drop GeoJSON](https://developers.google.com/maps/documentation/javascript/examples/layer-data-dragndrop)


