## Video Walkthrough
A video walkthrough can be found here: 
[Editing Tool Walkthrough](​https://youtu.be/WYdVjHIv8ag)

***
## Starting Annotation Editing Mode
To open the annotation editing mode, navigate to the menu bar. Under the tools menu, select "Add/Edit Annotations" and the editing control window will open.
<p align ="center">
<img src="https://user-images.githubusercontent.com/35878041/220189352-a26638ad-0516-4da0-ac90-65a026ebbb2f.png"></img>
</p>

### Controls Window
![Controls WIndow](https://user-images.githubusercontent.com/35878041/220189431-e028ca8a-6cef-47b0-9af5-9498034e1dde.png)

* Save
  * Save Changes
    * Saves edits to the datatype directly to the current file
  * Save As
    * Opens a dialogue window to select a location to save a new copy of the edited file
* Add/Delete
  * Add Bounding Box
    * Adds a new bounding box to the scene, centered on the vehicle. The box is automatically initialized with the first type of annotation listed in the dataset
  * Delete Bounding Box
    * Deletes the currently selected bounding box from the scene
* Tools
  * Current Tool Status
    * Displays the currently selected mouse tool
  * Toggle Translation/Rotation
    *Toggles current drag behavior of the mouse tool
  * Current Drag Mode
    * Toggles the direction of drag translation between "Horizontal"(X and Y axis) and "Vertical" (Z axis)
* Camera
  * Camera
    * Selects current camera view in the RGB camera window
* Properties
  * Annotation
    * Type
      * Displays the type of the currently selected annotation. Either "Predicted" or "Ground Truth" will be displayed depending on the annotation.
    * Class
      * Displays the current class of annotation and allows for changing the annotation type of the currently selected annotation
    * Add Custom Annotation
      * Opens the "Add Custom Annotation" dialogue, allowing entry of custom annotation classes. New classes are appended to the Class dropdown
  * Position
    * Displays and changes the X, Y, Z position of the currently selected annotation
  * Rotation
    * Displays and changes the X, Y, Z rotation of the currently selected annotation
> **_NOTE:_**Values are displayed in euler angles and newly entered values rotate the annotation by that angle
  * Scale
    * Displays and changes the X, Y, Z scale of the currently selected annotation
* Edit Annotation Mode
  * Exits annotation mode. If any changes have been made to the scene without saving, a confirmation window will display

***
## Adding a New Annotation
By clicking the "Add Bounding Box" button in the control window, a new annotation will be placed at the center of the scene on the vehicle. New annotations will be automatically set to the first annotation class in the class list.
## Selecting an Annotation
> **_NOTE:_** In order to select boxes in the scene, use CTRL + Left Click while clicking on a box

To select an annotation in the scene, hold CTRL and click near the center of the annotation. When a box is selected, the wireframe will be highlighted and a coordinate frame will be displayed at the center of the box. In addition, under the properties section of the control window will display the position, rotation, scale and annotation class of the selected box.

> **_NOTE:_** If it is difficult to select the particular box to modify, use the mouse wheel to zoom into the area where the box is located and try clicking again.
<p align="center">
<img src="https://user-images.githubusercontent.com/35878041/220191709-26e5ba8a-0989-4447-a3cb-262f3c7f9f88.png"></img>
</p>

## Modifying Annotation Properties
After selecting a box, the properties of the selected box will be displayed in the control window in editable fields. Inputting new values into any of the X, Y, Z fields will modify the particular property.  
> **_NOTE:_** Modifying values in the rotation fields will rotate the box by the given amount

Under the annotation section, the annotation class of the selected box can be changed. The box will change color to the selected annotation class.

## Changing the Annotation Class
After an annotation has been selected, in the properties section it will display the current annotation class for the box. To change the class, simply select the desired annotation class from the dropdown menu and it will automatically change the color of the box to reflect the new class.

## Using the Mouse Tools
Aside from selecting boxes using the mouse, hold SHIFT to click and drag a selected box around the scene. The mouse tool can be set to either translate the box around the scene horizontally or vertically, or it can be changed to rotate the box clockwise or counterclockwise around the Z axis.
