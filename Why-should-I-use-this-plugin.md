Synology PhotoStation and Media server relies heavily on thumbnails (small previews of the original photo) in various dimensions.
When uploading photos from Lr to PhotoStation via a standard HDD export, only the photo will be uploaded to the PhotoStation. In this case a process on the diskstation will be triggered to generate the thumbnails. Depending on the diskstation model this process will be somewhere between slow and annoying lame. Especially the DS 1xx and 2xx series are known to be very lame: thumbnail generation takes about a minute or more for one photo. This "speed" is inacceptable if we are talking about thousands of photos. 
The PhotoStation Upload plugin does pretty much the same as the Synology PhotoStation Upload application: it generates the thumbs on your PC/notebook and upload both the original photo and the thumbs to the PhotoStation so that as soon as you uploaded the photo, it is visible in the PhotoStation (and via Mediaserver through DLNA).

Besides that the plugin offers some real nice features, such as:
- integration into Lr as Export or Publish provider
- configurable small or large thumb set 
- configurable jpeg quality for the thumbnails
- support for photos in any colorspace 
- configurable sharpening of the thumbs
- configurable additional video resolution depending on the original video resolution
- support for video hard-rotation
