**Q: I get a Lr message box "...recordPublishedPhotoUrl: must be called after recordPublishedPhotoId" when I'm publishing photos. What does it mean?**

**A:** The message is a little bit misleading (see [Rob Cole's post](https://feedback.photoshop.com/photoshop_family/topics/lightroom_sdk_rendition_recordpublishedphotoid_url) on this issue). 
In fact, you'll get this error when you try to publish two or more photos with the same filename to the same target album in Photo Station. If more than one photo with the same filename is uploaded to the same target album in Photo Station, it will conflict in two places:
- the photos will overwrite each others in Photo Station (the last published photo will survive)
- recordPublishedPhotoId() won't work, but that method has no treatable return code, so the following recordPublishedPhotoUrl() will raise the exception

Most likely, this happens because you are publishing different photo versions (with the same filename) from a directory structure to flat target album in Photo Station or because you are uploading a RAW and JPG version of the same photo to the same target album. While the first case can only be solved by renaming the different photo version, the latter case can be handled by the plugin's setting 'RAW+JPG to same Album'.
