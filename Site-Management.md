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
### Generating image from satellite source
Different satellite image providers can provide a large image with the 2x pairs of lat/long values that define the boundaries or tiled images with individual lat/long boundaries to allow visualization of the images.
Ensure the image is compatible with the projection used by Google so it aligns with GPS

## KML overlay (NOT SUPPORTED)
This feature is not currently supported by the UI. Here is an example that shows how to [Display KML files using the Google Maps API](https://developers.google.com/maps/documentation/javascript/kml). 
One drawback is these KML files have to be on public URLs. 

Other KML parsers can be used that can use local KML files such as [geocodezip](https://github.com/geocodezip/geoxml3)


## GeoJSON overlay (NOT SUPPORTED)
This feature is not currently supported by the UI. An example of displaying GeoJSON data is here: [Drag and Drop GeoJSON](https://developers.google.com/maps/documentation/javascript/examples/layer-data-dragndrop)


