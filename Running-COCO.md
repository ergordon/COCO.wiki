This page will serve as a guide for running the software.

COCO is designed to perform all the scanning and post-processing computation from one file. The process begins with scanning the array. To begin, Open Anocanda Prompt and navigate to the main folder. 

On the EPLab computer...

`cd Desktop/COCO`

Activate the CNC python enviorment. This enviorment has all the libraries nessecary for running coco. 
To do this...

`activate CNC`

Once the python enviorment has been activate, we can now run the scripts in the folder. 

## Scanning the Array
Ensure that the CNC is powered on and connected to the computer. Ensure that the camera is powered on and connected to the computer. 

The only script that will generate g-Code and take pictures of the array is coco.py. To run coco.py, simply type into the Anaconda Prompt

`python coco.py`

You will be asked 3 things.
1. Filename: This can be called anything you wish. This will be the naming convention used for all results from this test/run.
2. Array Width: The array width in cm
3. Array Length: The array length in cm

Immediatly, you should see a new directory created with your chosen filename. Within this folder will be the g-code labeled "your_filename.nc". Also in this folder are all data csv's and all images being collected. When the CNC has finished scanning the array, the user will be prompted with

"Press <Y> to move forward with post-processing, <N> to end here."

Typing "Y" will do the post processing, and "N" will close everything. 

## Processing the Images

If you selected To process the images, navigate to the project folder, activate the CNC python environment and run the main.py python script all in the Anaconda Console.

`python main.py --path YOUR_FILENAME`

For example, if when I ran coco.py I selected my filename to be "BetaTest11", then I would input...

`python main.py --path BetaTest11`