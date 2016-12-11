**Q: I get a Lr message box "...recordPublishedPhotoUrl: must be called after recordPublishedPhotoId" when I'm publishing photos. What does it mean?**

**A:** The message is a little bit misleading (see [Rob Cole's post](https://feedback.photoshop.com/photoshop_family/topics/lightroom_sdk_rendition_recordpublishedphotoid_url) on this issue). 
In fact, you'll get this error when you try to publish two or more photos with the same filename to the same target album in Photo Station. If more than one photo with the same filename is uploaded to the same target album in Photo Station, it will conflict in two places:
- the photos will overwrite each others in Photo Station (the last published photo will survive)
- recordPublishedPhotoId() won't work, but that method has no treatable return code, so the following recordPublishedPhotoUrl() will raise the exception

Most likely, this happens because you are publishing different photo versions (with the same filename) from a directory structure to flat target album in Photo Station or because you are uploading a RAW and JPG version of the same photo to the same target album. While the first case can only be solved by renaming the different photo version, the latter case can be handled by the plugin's setting 'RAW+JPG to same Album'.

If you cannot figure out which photos are causing this issue try this:
- make sure you have Photo StatLr v6.1.6 or later installed
- select all photos of the respectice Published (Smart) Collection and apply "Mark to Rpublish" in the context menu
- Publish all photos using Publish mode "Check Existing"
- when the error message "recordPublishedPhotoUrl:..." appears, do not click the 'OK' button, but open the Photo StatLr logfile
- copy the destination path shown in the last line of the logfile, e.g.:<br>
19:37:32, INFO : CheckExisting: No upload needed for "_\<source path\>_" to "_\<destination path\>_" 
- click 'OK' in the error message box and let the "CheckExisting" process finish its job
- re-open the logfile again and search for the copied destination path 
- you will find two lines with that particular destination path: check the belonging source paths:<br>
     - the source paths are identical: you are trying to upload multiple virtual copies w/ conflicting or missing copy names. Adjust the virtual copy names to be unique for the photo
     - the source paths are identical except the filename extension: 'RAW+JPG to same Album' should solve the issue
     - the source paths are different: adjust the copy mode ('Flat' or 'Mirror ..'), the 'Target Album:' and the 'Rename To:' settings of the collection so that no two photos of your collection will be uploaded to the same destination path
 

