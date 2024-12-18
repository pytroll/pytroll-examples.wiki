### Welcome to this Wiki Page on **How to generate Satellite Imagery using Trollflow2**.  
In this page you will find a quick but in depth guide on how to configure _.YAML_ files (which are the base of the Trollflow2 system) so to obtain satellite imagery using Pytroll - Satpy. 

#### For information on how to install Trollflow2 using Dockers, please refer to &rarr; https://github.com/pytroll/pytroll-examples/wiki/Trollfow2-Installation-Tutorial
---

Firstly, we need to understand how to navigate inside the docker. A usual directory path to the configuration files is the following: 

`/home/user/dockers/pytroll/mnt/trollflow2/config_seviri_hrit`

where **mnt** refers to the mount directory for production and **config_seviri_hrit** to the folder where we store the configuration files


---
WARNING! If you would like to decorate the image with a logo, outline of the coasts or a piece of text, first it is necessary to install **pydecorate** on the python-conda environment of the Docker. 
