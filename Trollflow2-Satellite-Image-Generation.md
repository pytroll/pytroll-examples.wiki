## Welcome to this Wiki Page on **How to generate Satellite Imagery using Trollflow2**.  
In this page you will find a quick but in depth guide on how to configure _.YAML_ files (which are the base of the Trollflow2 system) so to obtain satellite imagery using Pytroll - Satpy. 

For information on how to install Trollflow2 using Dockers, please refer to &rarr; https://github.com/pytroll/pytroll-examples/wiki/Trollfow2-Installation-Tutorial

First, we need to understand how to navigate inside the docker. A usual directory path to the configuration files is the following: 

`/home/user/dockers/pytroll/mnt/trollflow2/config_seviri_hrit`

where **mnt** refers to the mount directory for production and **config_seviri_hrit** the folder where we store the configuration files. We can choose to have as many configuration directories as satellites we want to process data from, or instead create separate dockers for separate satellites.  

As an example, we will consider what is inside the `config_seviri_hrit` folder. In there we should find the following information: 

- areas.yaml
- environment.yaml
- segment_gatherer.yaml
- trollflow2_seviri_hrit.yaml
- supervisord.conf
- supervisord.pid
- trollstalker.ini
- trollstalker_logging.ini
- _/composites_
- _/enhancements_
- _/readers_
- _/writers_

The `areas.yaml` and the directories can be obtained directly from the Satpy repository &rarr; https://github.com/pytroll/satpy/tree/main/satpy 
Whilst the other files are available from the Trollflow2 repository &rarr; https://github.com/pytroll/trollflow2/tree/main/examples/docker/config_seviri_hrit 

---
Now we will get into each separate file and describe its main function. 
### 1. `areas.yaml`
This file contains a set of pre-defined areas to be used for resampling purposes. These areas can be altered if needed and new ones can be also created. They represent the region of interest when generating satellite images. In the trollflow2_seviri_hrit.yaml, when we select an area, it will be searched for inside this file.

### 2. `environment.yaml` 
This file contains a list of all the Python packages that are a prerequisite for the full processing. It should look something like: 
![Captura desde 2024-12-19 09-44-19](https://github.com/user-attachments/assets/aa8c5466-0cf6-4fe9-948a-8247a968142f)

### 3. `segment_gatherer.yaml`
In this file it is defined the name pattern of the satellite files, as well as what files are critical (for example: EPI & PRO files). This file is specific for each kind of satellite.
![Captura desde 2024-12-19 09-46-12](https://github.com/user-attachments/assets/f87535ad-c4d4-43b5-a357-bbf1bc45d2ca)

### 4. `trollflow2_seviri_hrit.yaml`
This file is the most important one because in there we can define exactly what composites and datasets will be generated and for how many different regions. 

CAUTION! YAML files are VERY specific about indentation, so even the slightest displacement can translate into an error on the process. An extensive guide on how to write this type of files can be found here &rarr; (link to a new WIKI) 

An example of an operative file is as follows: 
![Captura desde 2024-12-19 12-19-46](https://github.com/user-attachments/assets/eb7e4195-4baf-4e97-b1b7-c331b5df7e38)

### 5. `supervisord.conf` & `supervisord.pid`
The Supervisord website is made of two different files. The .conf contains all the specifications of the production chain, so this file is more or less the 'brain' of Trollflow2. The structure is composed of the relative paths and constants that the Pytroll scripts are summoning on. 


### 6. `trollstalker.ini` & `trollstalker_logging.ini`


### 7. `/composites`


### 8. `/enhancements`


### 9. `/readers`


### 10. `/writers`

---

**WARNING!** If you would like to decorate the image with a logo, outline of the coasts or a piece of text, it is necessary to first install **pydecorate** on the python-conda environment of the Docker. To do so, we can access the terminal of the docker through the command `docker exec -it trollflow2 /bin/bash ` 

