# Site generation
1. Log into fleet management dashboard
2. Copy existing site and rename. Note the unique siteId. 
3. Drag the site to the proper GPS location of the new site
4. Update the `siteId` field on all robots to be associated with the site

# Creating a site overlay 
Overlays provide additional context to remote operators and can replace outdated or low-resolution satellite images. Below are instructions on how to create these overlays. 

## Image overlay
See examples of google maps image overlays here: [Custom Overlays](https://developers.google.com/maps/documentation/javascript/customoverlays)
Image overlays are positioned on a map using a boundary defined by four numbers:
1. The latitude + longitude of the south-west corner of the image
2. The latitude + longitude of the north-east corner of the image

The image can be stored locally on robots, or on public URLs. 

### Generating image from PDF
### Generating image from satellite source

## KML overlay

## GeoJSON overlay
This feature is not currently supported by the UI but an example drag/drop is here: [Drag and Drop GeoJSON](https://developers.google.com/maps/documentation/javascript/examples/layer-data-dragndrop)


