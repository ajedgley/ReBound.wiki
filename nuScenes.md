## Additional Dependencies
nuScenes requires the installation of pyarrow to function correctly
```
pipenv install pyarrow
```
### Running the conversion tool
```
pipenv run python3 nuscenes-ct.py -f <input_path> -o <output_path> -p <predicted path> -v <version name>
```
> **_NOTE:_** You may have to switch **python3** to **python**

### Launch Options
* -f Specifies the input dataset file. This file is expected to be a nuScenes directory containing one or multiple scenes with the correct metadata in the root of this directory.
* -o The output path and name for the LVT directory that will be created
* -p The input path for the predicted data. The conversion tool expects this data to be a JSON file that conforms to the results format found here https://github.com/nutonomy/nuscenes-devkit/tree/master/python-sdk/nuscenes/eval/detection
  * If you have a different predicted data format, it is fairly straightforward to modify our conversion function to work with your format. More details are in the "Creating your own conversion tool" section
* -v The version name of this dataset. eg: v1.0-trainval or v1.0-mini
### Specifying which scenes to convert
nuScenes directories can contain more than one scene. To accommodate this, directly after running the tool, a prompt appears where you can input of list of scene names to convert. If you want to convert all scenes, you can ignore this prompt and just press enter to continue converting all scenes.

The tool automatically knows what scenes correspond to the predicted data provided in the results format specified above. If a scene doesn't have matching predicted data, it will still convert it. You can still visualize scenes without predicted data.

### Running the Export Tool
```
pipenv run python3 nuscenes-rt.py -f <input_path> -o <output_path> -p <predicted path> -v <version name>
```
### Launch Options
* -f Specifies the location of the LVT data to be exported to nuScenes data
* -o Specifies the output location for the exported data
* -p Specifies the location for the predictive data associated with the dataset
* -v Specifies the version of the data associated with that dataset. eg: v1.0-trainval or v1.0-mini  