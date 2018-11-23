This page will serve as a guide for running the software.

COCO is designed to perform all the scanning and post-processing computation from one file. The process begins with scanning the array. To begin, Open _Anocanda Prompt_ and navigate to the main folder. 

On the EPLab computer...

`cd Desktop/COCO`

Activate the CNC python environment. This environment has all the libraries necessary for running coco. 
To do this...

`activate CNC`

Once the python environment has been activate, we can now run the scripts in the folder. 

## Scanning the Array
Ensure that the CNC is powered on and connected to the computer. Ensure that the camera is powered on and connected to the computer. 

The only script that will generate g-Code and take pictures of the array is _coco.py_. To run _coco.py_, simply type into the _Anaconda Prompt_

`python coco.py`

You will be asked 3 things.
1. **Filename:** This can be called anything you wish. This will be the naming convention used for all results from this test/run.
2. **Array Width:** The array width in cm
3. **Array Length:** The array length in cm

Immediately, you should see a new directory created with your chosen filename. Within this folder will be the g-code labeled _"your_filename.nc"_. Also in this folder are all data csv's and all images being collected. When the CNC has finished scanning the array, the user will be prompted with

_"Press <Y> to move forward with post-processing, <N> to end here."_

Typing _"Y"_ will do the post processing, and _"N"_ will close everything. 

## Processing the Images

If you selected to process the images at a later point by selecting _"N"_ after scanning you can return to post processing by doing the following.

First, just like before, navigate to the project folder, activate the CNC python environment and run the _main.py_ python script all in the Anaconda Prompt.

`python main.py --path YOUR_FILENAME`

For example, if when I ran coco.py I selected my filename to be "BetaTest11", then I would input...

`python main.py --path BetaTest11`

## Image Results

After processing the photos, the results are stored in a number of forms and locations.Within the test directory will be 2 new folders:
1. **ImageResults** -- This folder has all the images with the bounding boxes observed. All image names correlate to their original photo one directory up.
2. **ResultsFigures** -- This folder PDF of all the data points processed. These figures cover a range of observations from hole location to hole size/shape.

All the data is stored in a holes.csv which has all recorded data from post processing. 