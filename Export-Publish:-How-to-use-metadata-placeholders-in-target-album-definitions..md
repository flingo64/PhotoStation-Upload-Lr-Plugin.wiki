**Metadata placeholders** can be used anywhere within a **target album** definition, which can be found in the "**Export**" dialog, the "**Published Collection**" and the "**Published Collection Set**" definition. They are evaluated during export/publish for each processed photo/video, so that the actual target album may be different for each processed photo/video.<br>
Metadata placeholders are used to define a metadata-based PhotoStation album layout, which may be completely different the local folder layout within the Lightroom Library. 

There are two different kinds od metadata placeholders:<br>
* __{Date \<format\>}__<br>
where \<format\> is a date-time format string that may contain the following special strings representing various date elements:<br>
%B, %b, %m, %d, %e, %j, %y, %Y, %H, %1H, %I, %1I, %M, %S, %p, %P, %%<br><br>
This placeholder will be substituted by the specified date elements of the capture date (DateTimeOriginal) of the processed photo/video.<br><br>
For a detailed description of the special formating strings, please refer to the documentation of the Lightroom SDK 5: LrDate.timeToUserFormat() (Copyright by Adobe Adobe Systems Incorporated)
	
* __{LrFM:\<key\>}__<br> 
where \<key\> is any of the following strings:<br>
keywordTags, keywordTagsForExport, fileName, copyName, folderName, fileSize, fileType, rating, label, title, caption, dimensions, croppedDimensions, exposure, shutterSpeed, aperture, brightnessValue, exposureBias, flash, exposureProgram, meteringMode, isoSpeedRating, focalLength, focalLength35mm, lens, subjectDistance, dateTimeOriginal, dateTimeDigitized, dateTime, cameraMake, cameraModel, cameraSerialNumber, artist, software, gps, gpsAltitude, creator, creatorJobTitle, creatorAddress, creatorCity, creatorStateProvince, creatorPostalCode, creatorCountry, creatorPhone, creatorEmail, creatorUrl, headline, iptcSubjectCode, descriptionWriter, iptcCategory, iptcOtherCategories, dateCreated, intellectualGenre, scene, location, city, stateProvince, country, isoCountryCode, jobIdentifier, instructions, provider, source, copyright, copyrightState, rightsUsageTerms, copyrightInfoUrl, personShown, nameOfOrgShown, codeOfOrgShown, event, additionalModelInfo, modelAge, minorModelAge, modelReleaseStatus, modelReleaseID, com.adobe.imageSupplierImageId, maxAvailWidth, maxAvailHeight, sourceType, propertyReleaseID, propertyReleaseStatus, digImageGUID, plusVersion<br><br>
This placeholder will be substituted by the specified metadata of the processed photo/video.<br><br>
For a detailed description of the meaning of the keys, please refer to the documentation of the Lightroom SDK 5: LrPhoto - photo:getFormattedMetadata() (Copyright by Adobe Adobe Systems Incorporated)

__Examples__:
	Target Album:{Date %Y}/{Date %m} Photo: captured 2015/07/06		--\> Upload to Album: '2015/07'
	Target Album:{Date %Y/%m}, 		Photo: captured 2015/07/06		--\> Upload to Album: '2015/07' 
	Target Album:{Date %y-%b}/{Date %d} Photo: captured 2015/07/06	--\> Upload to Album: '15-07/06'
	Target Album:{LrFM:cameraModel}/{isoSpeedRating} Photo: camera=Canon EOS 6D, ISO: 125	--\> Upload to Album: 'Canon EOS 6D/ISO 125'
	
	
__Important Note__:
Not all metadata may be present in each photo, in which case the corresponding placeholder will be substituted to an empty string. If you use such a metadata placeholder (e.g. {LrFM:rating}) as folder name, you will end up with different directory levels for photos with and without that metadata, 
	Target Album:{LrFM:rating}/{Date %Y/%m}, 		Photo: captured 2015/07/06, no rating 		--\> Upload to Album: '2015/07' 
	Target Album:{LrFM:rating}/{Date %Y/%m}, 		Photo: captured 2015/07/06, rating=2 		--\> Upload to Album: '2/2015/07' 

In order to generate a consistent album folder structure even when using such optional metadata, it is a good idea to use a directory prefix or suffix in such a case:
	Target Album:Rating_{LrFM:rating}/{Date %Y/%m}, 		Photo: captured 2015/07/06, no rating 		--\> Upload to Album: 'Rating_/2015/07' 
	Target Album:Rating_{LrFM:rating}/{Date %Y/%m}, 		Photo: captured 2015/07/06, rating=2 		--\> Upload to Album: 'Rating_2/2015/07' 

