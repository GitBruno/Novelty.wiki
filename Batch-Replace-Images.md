It can be quite painfull to update low-res RGB files with press-ready files. Generally the filename and extension changes.

This shows a quick way to replace images by updating their reference inside an IDML file using Regular Expressions.

  1. Save file as IDML
  2. Find and replace filenames inside IDML
  3. Load IDML back into InDesign 

## 1. Package IDML

[[/img/package.png]]

Package the native file ticking the  _Copy Linked Graphics_, _Update Graphic Links In Package_ and _Include IDML_ tickbox.

Add your _batched_ art (files you want to update to) to the links folder.


## 2. Update File References

Now that we have an IDML file we can start looking for the references.

In this example I will need to update all `.jpg`, `.jpeg` and `.png`'s with their press-ready counterparts [`.tiff`, `.psd`]

> Note: Normally I will also do some housekeeping by remove any trailing whitespace, replacing spaces and special characters with underscores but will only change the file extension for now.

### 2.1 Unpack IDML

To work with the XML files within the IDML package we need to unzip it first:

    unzip docname.idml -d docname

You can also use the [idmlZipUnZip.zip](http://www.indesignsecrets.com/downloads/idmlZipUnZip.zip) droplet if you have permission to run software from unindentified developpers. You can also use this to repack the file as descibed below. 

Image references are on multiple places, so we need to target multiple files:

  * META-INF/metadata.xml
  * MasterSpreads/*.xml
  * Spreads/*.xml
  * Stories/*.xml

### 2.2 Run the query.

It is relativly safe to target all files in the folder. The following expression targest all image references inside the _Links_ folder:

    (?<=\/Links\/)(.+\.)(jpe?g|png)(?=[\<"'])

It captures two groups, Group 1 is the filename incl. period. Group 2 is the file extension (`jpg`, `jpeg` or `png`)

Replace with `\1psd` to update extension to `.psd`.

> `$1psd` if your engine handles capture groups differently


## 3. Repack IDML

As with ePub, when we zip our IDML file back up, we need to do add the mimetype first, without compression.

    zip -X0 docname.idml docname/mimetype

Now we can add the rest of the files using compression, excluding the files we allready zipped (`mimetype`) and ofcourse we don't want those pesky `.DS_Store` files either.

    cd docname
    zip -rDX9 ../docname.idml * -x *.DS_Store -x mimetype

Now you should be able to open the IDML back into InDesign with updated IDML in InDesign. Your files should have all updated.
