#Mugo DAM extension

mugo_dam stands for Mugo Digital Asset Manager. It has 2 parts: the Mugo DAM Server and this eZ Publish extension (client side integration to access the DAM Server). This eZ Publish extension comes with a new datatype for images. The datatype features an enhanced image upload interface supporting drag and drop of images.

Images uploaded by the user do not get stored in the usual way eZ Publish stores content images; instead, images are stored on the Digital Asset Server. The Digital Asset Server is a separate service (idependent of eZ Publish) supporting image-uploading and image-serving in different formats (similar to eZ Publish's image aliases).

##The datatype
The eZ Publish datatype is called 'dam_images'. It is responsible to store the references to the images on the image server -- it is not storing the images locally. The datatype stores those references in an associated array:

array(
  'standard' => '/link/to/image.jpg',
  'square' => '/link/to/square_image.jpg',
)

The array key is the ratio identifier 'standard' or 'square'. So a single attribute instance is able to store multiple images (that's different to the eZ Publish standard image datatype). Do not confuse 'ratio' with image aliases. Because each ratio has one original image the user uploads - and for each ratio image you can have multiple image aliases.
This associated array gets serialized and stored in the 'data_text' field in the database.

##The attribute_view_gui template

In the templates you can use the attribute_view_gui to render an image. Following parameters are supported:
* image_alias
* image_ratio_identifier

Please write your own view template if you need a more complex solution to render img tags. An alternative is to use a template operator called 'image_url'. You'd execute the operator on a DAM image attribute and you have to option to specify 3 parameters:
* alias
* image_ratio_identifier
* protocol ('http', 'https', 'none', 'auto')

Here is an example:
`{def $image_path = $attribute|image_url( 's300x200', 'standard', 'none' )}`

It would produce a URL similar to '//images.domain.com/path/to/image.jpg?alias=s300x200

