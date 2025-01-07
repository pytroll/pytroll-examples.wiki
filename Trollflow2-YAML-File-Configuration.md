Welcome to this Wiki-Tutorial, where you will find information on how to set up a Trollflow2 YAML file. 
Specifically, in this page we will follow the case of setting up an operational Trollflow2 chain with MSG HRIT SEVIRI data.  

The first and most necessary step is to create a .yaml file inside `/home/user/dockers/pytroll/mnt/trollflow2/config_seviri_hrit` or the related path you may have defined in your machine.  

Inside this folder we should have a file named `trollflow2_seviri_hrit.yaml` which will contain all the information related to our satellite processing set up. 

## Configuration of `trollflow2_seviri_hrit.yaml` 
### Step 1. Definition of the satellite version 
Since we establish that in this tutorial we will be working with MSG HRIT SEVIRI data, 

![Captura desde 2025-01-07 15-24-59](https://github.com/user-attachments/assets/b5b9819d-e892-4855-b23c-d1095b217c2c)

### Step 2. Definition of area

For this step we need to refer to the `areas.yaml` file we should have inside the same folder. And indeed, we are selecting an area inside a file based on the definition from a different file. 

### Step 3. Definition of products

![Captura desde 2025-01-07 15-24-06](https://github.com/user-attachments/assets/09bca872-4aee-47ea-b4e8-1919855631cd)

### Step 4. Definition of workers
This is the last step of the file and it should usually look like this:
![Captura desde 2025-01-07 15-25-23](https://github.com/user-attachments/assets/10e24ba5-9a33-42a0-bae3-55388f312e4b)


