Welcome to this Wiki-Tutorial, where you will find information on how to configure properly a Trollflow2 YAML file. 
Specifically, in this page we will follow the case of setting up an operational Trollflow2 YAML file that executes a chain production of satellite imagery with MSG HRIT SEVIRI data.  

The first and most necessary step is to create a .yaml file inside `/home/user/dockers/pytroll/mnt/trollflow2/config_seviri_hrit` (or the related path you may have defined in your machine).  

Inside this folder we should have such file named `trollflow2_seviri_hrit.yaml` which will contain all the information related to our satellite processing set up. 

## Configuration of `trollflow2_seviri_hrit.yaml` 
### Step 1. Definition of the satellite version 
At the top of the file we first define the output directory, the subscribe and publish topic, the reader, the filename pattern and the sun zenith latitude and longitude.  

If `delay_composites: True`, Trollflow will consider if the composites you will select later share some channels, and if that is the case (mostly true), the images will be processed in a single batch instead of one by one.

Since we establish that in this tutorial we will be working with MSG HRIT SEVIRI data, for this first step, you should have something similar to this in terms of parameters:

![Captura desde 2025-01-07 15-24-59](https://github.com/user-attachments/assets/b5b9819d-e892-4855-b23c-d1095b217c2c)

### Step 2. Definition of area

For this second step we need to refer to the `areas.yaml` file we should have inside the same folder. And indeed, we are selecting an area in a file based on the definition of such area inside a different file.  
If we take a look inside areas.yaml, we can find the following information:  

![Captura desde 2025-01-08 11-21-05](https://github.com/user-attachments/assets/462e6653-e0a3-424c-9317-6c9d68aa2034)

We can either select one of the predefined areas Pytroll offers, or create a custom one. If you want to create a custom one, it is possible if you know the parameters that define such area. Here is an example of a predefined area for Europe. 

euro1:  
description: Euro 4km area - Europe  
projection:  
proj: stere  
ellps: bessel  
lat_0: 90.0  
lon_0: 14.0  
lat_ts: 60.0  
shape:  
height: 4096  
width: 4096  
area_extent:  
lower_left_xy: [-2717181.7304994687, -5571048.14031214]  
upper_right_xy: [1378818.2695005313, -1475048.1403121399]  

### Step 3. Definition of products  
In this third section is where we can select which product will get developed. The main principle is basically writing the standard name of a composite, which is usually the same as the product name. After that we should repeat the following information for as many types of image formats as we wish to have.
* Overlay: Coast and border lines can be added on the images. For that, we assign `/mnt/shapes` inside the container to a folder where we should have the following package dumped: [Shoreline / Coastline Data](https://www.ngdc.noaa.gov/mgg/shorelines/). It is also important to note that this folder is created through the `Dockerbuild` file (for more in depth explanation check out [Trollflow2 Installation Tutorial](https://github.com/pytroll/pytroll-examples/wiki/Trollflow2-Installation-Tutorial))

![Captura desde 2025-01-07 15-24-06](https://github.com/user-attachments/assets/09bca872-4aee-47ea-b4e8-1919855631cd)

* The skeleton of a product usually follows this pattern:
  - Formats 
    - Format and writer of the format
    - Overlay
      - Coast directory
      - Colour
      - Resolution
      - Width 
    - Decorations
      - Text
      - Text alignment
      - Font
      - Font_size
      - Height
      - Background colour
      - Background opacity
      - Line (colour of the font)
  - sunzen_maximum_angle (if necessary)  

!! It is VERY IMPORTANT to make sure the spacing between rows always follows this hierarchy, so the best option is to edit the file through Visual Studio Code or any software that lets you clearly see how many spaces are between characters. If not, Trollflow2 will return an Error that usually relates to `/t` or `/n`. 

### Step 4. Definition of workers
In the last step of the YAML file configuration for Trollflow2, we need to specify which Python plugins are needed in order to execute the Satpy commands. The basic structure is through using workers, and the minimum needed are the following ones:
![Captura desde 2025-01-07 15-25-23](https://github.com/user-attachments/assets/10e24ba5-9a33-42a0-bae3-55388f312e4b)  

First, we create the Satpy scene and check the sun zenith angle. After that, the composites are loaded and the data is resampled. Finally, the datasets are saved and the FilePublisher is the last plugin called, which closes the project and makes sure all the files have been generated and dumped on the output folder correctly.

_Tutorial by @martabalague99_
