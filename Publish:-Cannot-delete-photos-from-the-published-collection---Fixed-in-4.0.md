**This issue was fixed in v4.0. The FileStation API is no longer used.**

***

**Q: When I delete a photo from a published collection and I click on publish again, I get an error dialog saying "Internal error: deletePhotosFromPublishedCollection: did not call deletedCallback function". I am able to delete the photo in PhotoStation with the configured account, though.**

**Logfile (loglevel=Debug):**<br>
`10:04:19: deletePic: LrHttp.post(https://diskstation.at.home:5001/webapi/FileStation/file_delete.cgi, api=SYNO.FileStation.Delete&version=1&method=delete&path=/photo/album/DeleteMe.jpg)`<br>
`10:04:19: Got Body:`
`{"error":{ "code":900,"errors":[{"code":407,"path":"/photo/album/DeleteMe.jpg"}]},"success":false}`<br>
`10:04:19: deletePhotosFromPublishedCollection: "album/DeleteMe.jpg" failed!`<br>

**A:** Due to missing API documenation the plugin uses 2 APIs that work on probably different user accounts / permissions: the PhotoStation Upload API and the FileStation API (which is used for delete). So, you may be able to delete a photo in PhotoStation, but not via FileStation. Please, check if you can delete the file via the FileStation (or probable via file share connection to the /photo share) using the configured account and see if it works or if you can adjust permissions accordingly. Otherwise, you may also configure a different account for the FileStation API in the plugin.