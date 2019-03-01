This page will serve as a guide for running the software.

COCO is designed to perform all the scanning and post-processing computation for characterizing the thruster surface. The process begins with scanning the array. To begin, Open _Anocanda Prompt_ and navigate to the main folder. 

On the EPLab computer...

`cd Desktop/COCO`

Activate the CNC python environment. This environment has all the libraries necessary for running coco. 
To do this...

`activate CNC`

Once the python environment has been activate, we can now run the scripts in the folder. 

## Scanning the Array
For the initial set up:
1. Ensure that the camera is powered on and connected to the computer. 
2. Using the _AmScope_ application, position the CNC so that it views the corner of the thruster. 
 * This can be done manually by turning the lead screws on the CNC when powered off. 
 * [Recommended] Alternatively, the _CNC Controller_ application can be used with the CNC powered on and connected. With this option, the +X, +Y, -Y, -X, etc buttons can be used to maneuver the CNC. In addition, you must reset the CNC by unplugging and reconnecting it from the computer. Your set up should look like this. The amount of array present in this image is the ideal starting location for test.
![CNC Corner Location Calibration](https://github.com/ergordon/COCO/blob/master/imgWiki/calibration.JPG)
4. Ensure that the CNC is powered on and connected to the computer. 

The only script that will generate g-Code and take pictures of the array is _coco.py_. To run _coco.py_, simply type into the _Anaconda Prompt_

`python coco.py`

You will be asked 3 things.
1. **Filename:** This can be called anything you wish. This will be the naming convention used for all results from this test.
2. **Array Width:** The array width in cm
3. **Array Length:** The array length in cm

Immediately, you should see a new directory created with your chosen filename. Within this folder will be the g-code labeled _"your_filename.nc"_. Also in this folder are all data csv's and all images being collected. When the CNC has finished scanning the array, the user will be prompted with

_"Use Microsoft Image Composite Editor to create a stitched image. Name the stitched image Stitched.jpg and place it into the project folder"_

Do as it says.

## Stitching the Images

This process is the most manual intensive and uses Microsoft Image Composite Editor (ICE) to stitch the images. To maximize time, this process can be done while the CNC is still running so long as it has completed collecting images for a sweep.

1. Open Microsoft Image Composite Editor and select "New Panorama From Images"
2. Navigate to the test folder within the COCO Directory. Within this folder, navigate to "ImageResults" and select the first row "Row0" or the row you would like to stitch. 
3. Select all of the images in the folder. If you see new photos still populating the folder, the CNC is still scanning that row and you must wait. Press OK
4. To the right column, select the "Structure Panorama" option and match to these settings:
* Planar Motion
* Initial Corner and Direction = orientation of CNC motion and all photos in one row or column
* Angular range = Less than 360
* Overlap: Vertical = 70%, Search Radius = 100%, Horizontal should be grayed out when stitching images in the row folder.
![Image Row Sweep ICE Stitching](https://github.com/ergordon/COCO/blob/master/imgWiki/ICE.JPG)
5. Click Next until you reach the "Export" tab.
6. Save the image by the row name in the ImageResults folder as a *.jpeg with "Superb" quality.
7. Repeat for every row.

Once all the rows have been stitched, you will stitch all of the stitched rows together. 
1. Import all of the row# stitched images created into ICE. All the setting will remain the same except for planar motion and now Horizontal=40% and vertical should be greyed out.
![Stitching Stitched Rows Together](https://github.com/ergordon/COCO/blob/master/imgWiki/ICERows.JPG)
2. Click Next and let the image stitch. Under the "Stitch" tab, zoom into the image. To the best of your ability, align the channels so that they are as straight as possible.
3. Click Next. Under the "Crop" tab now, crop the image so that you only include the array.
4. Export the image and name it "Stitched.jpg" with superb quality. 

![Complete Stitched Image (Low Res)](https://github.com/ergordon/COCO/blob/master/imgWiki/array.jpg)

Note: You could stitch all the the photos together and change the settings to create our final panorama. This however takes much longer in processing time, requires array to be fully scanned before starting the process, and is more difficult to check for errors. 

## Processing the Images
To begin image processing, Open _Anocanda Prompt_ and navigate to the main folder. 

On the EPLab computer...

`cd Desktop/COCO`

Activate the tensorflow python environment. This environment has all the libraries necessary for running the tensorflow object detection neural network. To do this...

`activate tensorflow`

Once the python environment has been activate, we can now run the scripts in the folder. Run the channelDetection python script

`python ChannelDetection.py`

You will be prompted for the test name. Simply input whatever you named the test that was run. For example "FullScanTest". 
You will also be prompted for the size of test dimensions (usually the size of the array). Simply put in the values inputted when running _coco.py_.

After inputting the parameters, the neural network will begin scanning the entire array. This is a time intensive operation and typically takes 2hours to finish scanning the complete 7x3.4cm array. This operation results in:
* A _Channels_ folder containing images of _Dark_, _Grey_, and _Light_ channels with the sub-image detected in.
* A _Detections_ folder containing each sub-image and the neural network visualized detections.
* _Channels.csv_ with all the channel information we could want. 

Once scanning is complete, you can close the anaconda prompt console with tensorflow.

## Viewing Results
After processing the stitched image, the following can be performed to show the surface profile. In the Anaconda Prompt Console with the CNC virtual environment running, run the following command.

`python runPlotter`

This will scan the .csv file and create the necessary plots for characterizing the array surface. This script produces a...
* **ResultsFigures** -- A folder containing .jpg of all result figures.
* **Test_Stats.txt** -- A file containing important stats regarding the thrusters surface.

1. `python runPlotter --compare True` - Compare data from two different test side by side
2. `python runPlotter --range True` - Define a range or section you wish to look at
3. `python runPlotter --compare True --range True` - Compare data and define a range.