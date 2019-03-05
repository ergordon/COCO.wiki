Under Construction

# Microscope/Camera

The system uses the _AmScope HD200VP-UM 1080P_ camera attached to a 5X magnification scope. The camera is equipped with a color _Sony IMX236 CMOS sensor_ with a pixle size of 2.8. The camera is capable of capturing still images with a resolution of 2MP. The camera and microscope are integrated easily with no additional manufacturing required. The two rest on the Z-Axis base of the CNC, fixed using a 3D printed structure. 

# CNC

The primary system was constructed from a _Zen Toolworks 7x12 inch CNC Kit_. This kit was chosen due to its low-cost and modularity. The CNC uses a Arduino controller fitted with a grbl shield. This allows the system to be controlled by g-code. Currently, the only way to control the CNC is via a grbl graphic user interface or via g-code scripts. This greatly affect the development and design for the software architecture. 

# GRBL Controller

# LED Array Bed

The LED backlight is used for channel-blockage inspections. By providing a direct light source to the array face opposite of the camera, it is possible to capture channel-blockages by noting which channels are illuminated in the camera. The system consists of an LED-array of approximately 200 White LED's. The circuit is placed within a 3D printed rig to allow for thruster-array alignment. This will give the apparatus a standard for placing the thruster on the stand allowing repeatable and comparable runs.