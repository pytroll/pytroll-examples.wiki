Welcome to this Wiki Page on **How to generate Satellite Imagery using Trollflow2**.  
In this page you will find a quick but in depth guide on how to configure _.YAML_ files (which are the base of the Trollflow2 system) so to obtain satellite imagery using Pytroll - Satpy. 

For information on how to install Trollflow2 using Dockers, please refer to &rarr; https://github.com/pytroll/pytroll-examples/wiki/Trollfow2-Installation-Tutorial

Firstly, we need to understand how to navigate inside the docker. A usual directory path to the configuration files is the following: 

`/home/user/dockers/pytroll/mnt/trollflow2/config_seviri_hrit`

where **mnt** refers to the mount directory for production and **config_seviri_hrit** to the folder where we store the configuration files. We can choose to have as many configuration directories as satellites we want to process data from, or instead create separate dockers for separate satellites.  

As an example, we will consider what is inside the `config_seviri_hrit` folder. 
- areas.yaml
- environment.yaml
- segment_gatherer.yaml
- seviri.yaml
- trollflow2_seviri_hrit.yaml

---
WARNING! If you would like to decorate the image with a logo, outline of the coasts or a piece of text, it is necessary to first install **pydecorate** on the python-conda environment of the Docker. To do so, we can access the terminal of the docker through the command `docker exec -it trollflow2 /bin/bash `
