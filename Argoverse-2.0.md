### Additional Dependencies
Argoverse requires the installation of pyarrow to function correctly
```
pipenv install pyarrow
```
### Running the Conversion Tool
```
pipenv run python3 argoverse-ct.py -f <input_path> -o <output_path> -r <set recursive flag>
```
### Launch Options
* -f Specifies the location of the Argoverse dataset to convert to the LVT generic data format
* -o Specifies the output folder for the converted file
### Running the Export Tool
```
pipenv run python3 argoverse-rt.py -f <input_path> -o <output_path> -r <set recursive flag>
```
### Launch Options
* -f Specifies the location of the LVT data to be exported into the Argoverse data format
* -o Specifies the output folder for the exported  file