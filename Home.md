# Welcome to the Visage wiki!

The module consists of two classes - [DetectLandmarks](https://github.com/hriddhidey/visage/wiki/#detectlandmarks) and [ApplyMakeup](https://github.com/hriddhidey/visage/wiki/#applymakeup). The functionalities provided by them are as mentioned below:

## [DetectLandmarks](#detect-landmarks)
This class handles all operations related to facial landmark detection. It provides three functions-

<br />

### 1. get_face_data(image_file, flag):
_Returns all detected landmarks for a face._
  
**Arguments**:
1. `image_file`:
Either of three options:
  + (int) Image data after being read with cv2.imread()
  + File path of a locally stored image file.
  + Byte stream being received over multipart network request.
2. `flag (str)`:
Used to denote the type of image_file parameter being passed.
Possible values are `IMG_DATA`, `FILE_READ`, `NETWORK_BYTE_STREAM` respectively.
By default, its value is IMAGE_DATA, and assumes imread() has been performed, and the returned matrice is passed.

**Returns**: String with a list of all the detected landmark points of a face.

**Error**: Returns `None` if face not found in the image.

<br />

### 2. get_lips(image_file, flag):
_Returns points of lips for a face._

Arguments, return value, and error are all same as for `get_face_data()`

<br />

### 3. get_upper_eyelids(image_file, flag):
_Returns points of upper eyelids for a face._

Arguments, return value, and error are all same as for `get_face_data()`

<br />

## [ApplyMakeup](#apply-makeup)

This class handles the application of makeup. Functions available for use:

<br />

### 1. apply_lipstick(filename, red, blue, green):
_Applies lipstick on the passed image of a face._

**Arguments**:
  1. `filename (str)`: Path for stored input image file.
  2. `red (int)`: Red value of RGB colour code of lipstick shade.
  3. `blue (int)`: Blue value of RGB colour code of lipstick shade.
  4. `green (int)`: Green value of RGB colour code of lipstick shade.

**Returns**: `filepath (str)` of the saved output file, with applied lipstick.

<br />

### 2. apply_liner(filename):
_Applies black eyeliner on the passed image of a face._

**Arguments**:
1. `filename (str)`: Path for stored input image file.

**Returns**: `filepath (str)` of the saved output file, with applied lipstick.