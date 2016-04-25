# What's the problem?
Some of us have already invested a lot of time in designing and maintaining an elaborated Collection Set hierarchy that represents a well-structured collection layout according to grouping criteria that we believe to be helpful for organizing and finding photos. Now, when it comes to the point that we want to publish this well-organzized structure to an external target, we realize that this work is not usable by most of the available Publish Service Providers.

Lightroom simply does not support publishing of normal (not "Published") Collections or Collection Sets to a Publish Service. One of the reasons why it isn't supported is that a normal collection is just an object with a name and a position within a Collection Set, whereas Published Collections and Publish Collection Sets may hold various service specific settings.

# Basics on Published Collections
A Published Collection definition consists basicly of three parts:<br>
 1. its placement within a Publish Service's Collection Set hierarchy<br>
   A collection may be a root element or positioned somewhere within a collection set hierarchy. 
   Typically, a collection will inherit settings from its parent collection sets.<br>
   Important Note: the resulting publishing structure on the target is not neccessarily equivalent to the 
   published collection set structure, it depends on the collections target album definition
 2. its service specific settings:<br>
   Service specific settings may include target album definition and such
 3. the list of enclosed photos (Published Collection) or the criteria to be met by photos to be part of it (Published Smart Collection)

# Defining a Collection Set mirror with PhotoStation Upload
With PhotoStation Upload it is possible to define a mirror of a local Collection Set hierarchy. Depending on your needs and on the Collection Set structure and contents it may possible to define a mirror with just one single Published Collection or with multiple Published Collection that use identical or similar settings. All this is achieved by the use [metadata placeholders] (https://github.com/flingo64/PhotoStation-Upload-Lr-Plugin/wiki/Publish-and-Export:-How-to-use-metadata-placeholders-in-target-album-definitions). As you will see in the following examples that part 1 and 2 of the definition are easy, whereas part 3 is most of the time the hardest part. Let's start with an easy example.

## Collection Set hierarchy with multiple levels, each photo is in exactly one Collection
###Example structure
- 'Year/Year-Event'

### Typical solution
1. Define a Collection Set called 'All Photos By Year' with Target Album 'All Photos'<br>
   This will set the PhotoStation album "All Photos" as root folder for its child Published Collections
2. Define a Published Smart Collection called 'Mirror Yearly Collections'
	- select '__Flat copy to Target Album__'
	- as Target Album set: '__{LrCC:path ^[12]|?}__' and check '__Create Album, if needed__'<br>
	  'LrCC:path' means: all photos in this Published Collection (as defined in part 3) will be published to an album path (below 'All Photos', see part 1) that is identical to the path of the local Collection (LrCC:path) the photo belongs to. 
	  Since each photo of this Published Collection(as defined in part 3) may be member of more than one source collection, we need to define a match pattern for the source collection we want to mirror. '^[12]' is a regular expression that matches any local collection path starting with '1' or '2' (e.g. 1989, 2003, 2015, etc). Last but not least we will define what should happen to photos in this Published Collection, which are not member of collections matching our pattern. We use '|?' which stands for: required, do not publish if no matching collection is found. 
3. Define the match criteria for the photos of your Collection Set hierarchy to mirror
	- set no match criteria (i.e. all photos will match) or
	- set match criteria any of 'Collection' 'starts with' '19', 'Collection' 'starts with' '20'

### Description / Notes
- With this definition you get one big Published Collection containing all your photos of your local collection hierarchy starting with '1' or '2'. You could also define smaller Published Collection, let's say per decade by defining 3 collections with similar definitions and photo criteria:
   - collection 'The Nineties': Target ALbum '{LrCC:path ^199|?}
   - collection 'The 2000s': Target ALbum '{LrCC:path ^200|?}
   - collection 'The 2010s': Target ALbum '{LrCC:path ^201|?}
- if you cannot find a match pattern that includes all your local collection sets you want to mirror, then create a new collection set, name it 'By Year' and move all desired collection sets below it. Use '^By Year' as match pattern.
- If part 3 does not yield all photos that are part of the collection set to be mirrored, they will not be published and you won't see that they are missing
- If part 3 yields photos more photos than those that are part of the collection set to be mirrored, they will be left as 'New photos to be published' which is probably a better solution, since you now at least recognize photos missing in the source collections
- the PhotoStation Upload Service is not informed about changes to names or to the structure of your source collection set. Thus, if you change any of the names of your source collections to be mirrored, you will have to re-publish the affected photos manually.

## More examples to follow


