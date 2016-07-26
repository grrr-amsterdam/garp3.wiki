# Images

In general, Garp uses different types of images.

* Uploaded images - uploaded by a user, f.i. in the cms
* Static images - used in templates, part of the codebase
* Interface images - referred to from css, f.i. `button.png`


[Rendering images in a view](rendering-images)

## Uploaded images
These are generally stored in `(public)/uploads/images` on the local machine, or on Amazon S3.
Their location is configured in `application/

[Generating scaled uploaded images](generating-scaled-images)