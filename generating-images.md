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
