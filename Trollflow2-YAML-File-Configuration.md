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

We can either select one of the predefined areas Pytroll offers, or create a custom one. If you want to create a custom one, it is possible if you know the parameters that define 

### Step 3. Definition of products

![Captura desde 2025-01-07 15-24-06](https://github.com/user-attachments/assets/09bca872-4aee-47ea-b4e8-1919855631cd)

### Step 4. Definition of workers

This is the last step of the file and it should usually look like this:
![Captura desde 2025-01-07 15-25-23](https://github.com/user-attachments/assets/10e24ba5-9a33-42a0-bae3-55388f312e4b)

