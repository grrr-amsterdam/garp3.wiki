# Generating images

[Rendering images in a view](rendering-images)

[Generating images in a view](generating-images)

# Generating images
Every uploaded image has multiple _scaling templates_, defined in `application/configs/assets.ini`. You can create your own scaling template, setting proportions and cropping. Every uploaded image will be scaled to all configured image templates.
When you create a new template, you will have to generate the missing scaled images of the existing uploaded images. On the commandline, these are some options for that situation:

```bash
g image generateScaled 
g image generateScaled --template=medium_square
g image generateScaled --filename=picture.png
g image generateScaled --overwrite
```
This will take the source image (locally or on a file storage service like Amazon S3), generate the scaled versions, and write them back to wherever the source file is hosted.
The `filename` argument takes the name of a file (without the path) in `/uploads/images` .

# Rendering images from a view
## Rendering scaled uploads
Use the image helper to render an html image tag displaying a scaled version of an uploaded image. You can use this from within a view or partial:
```
<?php
echo $this->image()->render($imageId, $scalingTemplate);
?>
```
The $imageId is a database id of the image. Often, you can find this id directly in a relation column of another record, for instance: $this->user->avatar_id.
The $scalingTemplate is the name of the scaling template you'd like to use to render this image, for instance cms_preview. You can find and create these scaling templates in application.ini.


## Retrieving the url of a scaled upload
Use the image helper to retrieve the url of a scaled uploaded image. You can use this from within a view or partial:
```
<?php
echo $this->image()->getUrl($imageId, $scalingTemplate);
?>
```
The $imageId is a database id of the image. Often, you can find this id directly in a relation column of another record, for instance: $this->user->avatar_id.
The $scalingTemplate is the name of the scaling template you'd like to use to render this image, for instance cms_preview. You can find and create these scaling templates in application.ini.


## Retrieving the url of an uploaded image's source file
Use the image helper to retrieve the source file url of an uploaded image. You can use this from within a view or partial:
```
<?php
echo $this->image()->getSourceUrl($filename);
?>
```
The $filename is just that; the filename to the uploaded image, not including a host or path. If you only have the id, you will have to bind the Image model to your current model first, to retrieve the filename.


## Rendering a static image
A static image is not uploaded, but instead put there by a developer to be used as a graphic asset. It resides outside of the uploads directory, but on the CDN, whether that is local or on Amazon S3. Use the image helper to render an html image tag displaying a static image. You can use this from within a view or partial:
```
<?php
echo $this->image()->render($filename);
?>
```
The $filename is just that; the filename to the image, not including a host or path.

## Retrieving the url of a static image
Use the image helper to retrieve the url of a static image. You can use this from within a view or partial:
```
<?php
echo $this->image()->getStaticUrl($filename);
?>
```
The $filename is just that; the filename to the image, not including a host or path.