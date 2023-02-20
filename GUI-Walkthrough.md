# GUI Walkthrough
###  Video Walkthrough
Find a video walkthrough here:
[GUI Video Walkthrough](https://youtu.be/wKShXYItl-I)

***

## Running the application
While in the /src directory, you can use the following command to run the app:

### Linux - Bash
```
pipenv run python3 lct.py -f <Path_To_LCT_Directory>
```
### Windows - Command Prompt. Git Bash is not recommended
```
pipenv run python lct.py -f <Path_To_LCT_Directory>
```
> **_NOTE:_** You may have to switch to "pipenv run python" or "pipenv run python3" depending on your python setup.

### Page Layout
Our tool has 3 windows. A control window, a point cloud window, and an RGB image window. The user can resize these windows based on their preference and all graphics update accordingly.

***

## Controls Window
The controls window has 3 main sections: View, Scene Navigation, Annotation Control. As well as a menu bar at the top that provides access to other functionality
### Switching to different frames
The first option "Switch Frame" is used to step through frames, or to directly jump to a frame number
### Centering the point cloud view
After moving through the point cloud, it is sometimes useful to return to the original bird's eye view of the vehicle. The "Center Pointcloud View on Vehicle" does exactly that.
### Switching to different RGB Cameras
The drop-down menu next to "Switch RGB Sensor" is used to switch to different cameras. The heading of the currently selected camera is also shown in the pointcloud view as a red line centered on the vehicle.
### Searching for labels
If you don't see a certain annotation in the current frame, instead of manually searching the entire scene, you can select the annotation you want to search for using the Ground Truth Filter checkbox list. Clicking the "Next" and "Previous" buttons will jump between frames that actually contain the GT annotation you are searching for
### Filtering based on Confidence
Using the "Specify confidence threshold option" will set a minimum confidence score. After setting this value, the only annotations that will be displayed or searched will be at or above the specified confidence level. The level is a whole number that represents the confidence percentage. The user can also display the confidence levels of different objects using the "Show confidence Score" Checkbox
### Searching for errors
Since the names of predicted annotations may not match exactly with their ground truth counterparts, the user must specify the correct mapping between ground truth labels and predicted labels. This is done through the check-boxes at the bottom of the control window. The top set of check-boxes represent the GT labels, and the bottom set represent the Predicted labels. 
For example: lets assume that a user is trying to get a better idea of how well their model is detecting pedestrians. The dataset labels two classes of pedestrians: Children and Adults, but their model only labels generic Pedestrians. So the user would define the correct mapping by checking "Adult" and "Child" in the GT section of check-boxes and "Pedestrian" in the Predicted section. This tells the program that the GT annotations "Adult" and "Child" should match with the predicted annotation "Pedestrian"
Now the user can use the "Show unmatched GT annotations", "Show False Positives", and "Show Incorrect Annotations" check-boxes to only show the selected errors. This makes it easy to find errors in a cluttered scene.
### Searching entire scene for errors
The user doesn't have to manually search for errors in every frame. They can scan for errors through the scanning screen. This functionality is accessed through the "tools" drop-down in the menu bar at the top of the controls screen. Selecting the "Scan for errors" button will open a new window that shows a list of all the frames that contain the errors that are currently selected in the GUI. Opening each dropdown list of the frame has a list of the different errors. The user can then switch to the frame that has the error to visualize it.
​
## Point Cloud Window
### Navigation Controls
**Left mouse button:** Holding down the left mouse button while dragging allows the user to rotate the scene

**Right mouse button:** Holding down the right mouse button while dragging allows the user to translate the scene

**Mouse-wheel/scroll:** The mouse wheel or other scrolling gestures can be used to zoom in and out

**CTRL:** Holding down the control button and the left mouse button while dragging will also allow the user to translate the scene. This is useful when using a trackpad, since the right mouse button can be difficult to access.