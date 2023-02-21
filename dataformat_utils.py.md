## create_lct_directory() - Required
### Arguments:
* path <str>
  * Path to where the output should be stored
* name <str>
  * name of output directory
### Returns: None
This function sets up the basic framework of the target directory. It will create the cameras, bounding, ego, pointcloud, and pred_bounding directories.
> **_NOTE:_** This function should only be called once per scene

## create_rgb_sensor_directory()
### Arguments:
* path <str>
  * Path to directory created previously
* name <str>
  * Name of RGB sensor
* translation [x, y, z] 
  * List 3 of floats representing sensor's position with respect to the vehicle frame
* rotation: [w, x, y, z]
  * List of 4 floats representing sensor's rotation with respect to vehicle frame as a w,x,y,z quaternion
* intrinsic [3,3]
  * 3x3 matrix of floats represeting the sensor's intrinsic matrix
### Returns: None
This function should be called once per RGB sensor. It sets up the extrinsic and intrinsic data only.

## create_lidar_sensor_directory()
### Arguments:
* path <str>
  * Path to directory created previously
* name <str>
  * name of Lidar sensor
### Returns: None
This function simply creates a directory for each lidar sensor. The extrinsic sensor data is imported later.

## create_ego_directory()
### Arguments:
* path <str>
  * Path to directory created previously
* frame <int>
  * Zero-indexed frame that this vehicle frame data corresponds to
* translation [x,y,z]
  * List of 3 floats that represents the vehicle frame position with respect to the global frame
* rotation [w,x,y,z]
  * List of 4 floats that represents the vehicle frame rotation with respect to the global frame
### Returns: None
This function extracts the vehicle frame data. This function must be called once for each frame.

## create_frame_bounding_directory()
### Arguments:
* path <str>
  * Path to directory created previously
* frame_num <int>
  * Zero-indexed integer that specifies the frame this data corresponds to
* origins [n, 3]
  * n x 3 matrix that represents the list of box origins in vehicle frame
* sizes [n, 3]
  * n x 3 matrix that represents the sizes of the boxes should be given as [w, l, h] = [dim y, dim x, dim z]
* rotations [n, 4]
  * n x 4 matrix that represents the rotations of the boxes as a list of quaternions with respect to vehicle frame.
* annotation names [str]
  * List of strings representing the names of the boxes
* confidences [int]
  * List of integers representing the confidences of the boxes. This is a percentage value in [0,100]
* predicted <bool> default=False
  * Boolean that specifies if this is predicted or ground truth data
* id <str>
  * Unique identifier to track box across frames
* internal_pts <int>
  * Number of lidar points inside the box
* data <dict> default=None
  * Stores additional data as needed
### Returns: None
This function is used to import ground truth or predicted annotation data. The lists specified as arugments should all be the same length. The nth element in each list represents the nth box in the frame.
For ground truth boxes, the confidence should be 100

## add_rgb_frame_from_jpg()
### Arguments:
* path <str>
  * Path to directory created previously
* name <str>
  * Name of RGB sensor this image data corresponds to
* frame_num <int>
  * Zero-indexed integer representing the frame this data corresponds to
* input_path
  * Path to a jpg image that should be copied into the target directory
### Returns: None
This function is used to import rgb data. It should be called every frame for each camera sensor. This function assumes that the data is already stored in jpg format so it expects a path.
> **_NOTE:_** Alternatively a user can use "add rgb frame()" if the data isn't natively stored in jpg format

## add_rgb_frame()
### Arguments:
* path <str>
  * Path to directory created previously
* name <str>
  * Name of RGB sensor this image data corresponds to
* frame_num <int>
  * Zero-indexed integer representing the frame this data corresponds to
* image <object>
  * A PIL image object containing image data to be saved
### Returns: None
This function is used to import rgb data. Specifically it can save data from a PIL object, this is useful when the original data is not stored in jpg format
> **_NOTE:_** Alternatively a user can use "add rgb frame from jpg()" if they already have the image data saved in jpg format

## add_lidar_frame()
### Arguments:
* path <str>
  * Path to directory created previously
* name <str>
  * Name of Lidar sensor this data corresponds to
* frame_num <int>
  * Zero-index integer representing the frame this data corresponds to
* points [n, 3]
  * n x 3 list of floats that represent the list of points in vehicle frame
* translation [x,y,z]
  * List of flaots representing the sensor's translation from the vehicle frame
### Returns: None
This function is used to add lidar pointcloud data from one sensor for one frame. 
## add_metadata()
### Arguments:
* path <str>
  * The path to the LCT directory
* source_format <str>
  * The original datatype of the dataset (i.e. nuScenes, Waymo, Argoverse)
* files <str>
  * The list of files containing the extra data to recombine during export
### Returns: None
Recombines the metadata that was removed during the initial conversion to the LVT generic format. 
## add_timestamps()
### Arguments:
* path <str>
  * The path to the LCT directory
* timestamps <object>[N]
  * The timestamps for each scene
### Returns: None