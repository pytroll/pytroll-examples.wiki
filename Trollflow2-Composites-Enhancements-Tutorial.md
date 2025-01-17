_Welcome to this Wiki page!_

In here you will find all the information related with generating composites and making enhancements to Satellite Imagery through the use of Trollflow2.  
Since the steps are relatively similar for all cases, we will explain steps by step how to create a MSG SEVIRI HRIT composite that also has an enhancement associated to it.  

## 1. Generating the composite  

For this case we will illustrate how to generate the composite named 'natural_color'.  

IMPORTANT! Since it will be a Seviri HRIT composite, we need to edit the file `seviri.yaml` in the composites folder that we should have inside our main config folder (check [Trollflow2 Satellite Image Generation](https://github.com/pytroll/pytroll-examples/wiki/Trollflow2-Satellite-Image-Generation) for more information).  

This specific composite combines the following channels:
* IR_016
* VIS008
* VIS006
  
And does so by also taking into account that each channel should also be modified by applying a sun zenith correction.

In the `seviri.yaml` file, the composite should look like this: 

![Captura desde 2025-01-15 10-54-56](https://github.com/user-attachments/assets/d335afe5-f54b-442d-a34f-e0699d1f2b39)

In this example, we are using the GenericCompositor, which deals with creating basic single channel and RGB composites. Refer to [Satpy Composites](https://satpy.readthedocs.io/en/stable/composites.html) for all the available composites. Another interesting one to use is the SingleBandCompositor which keeps the attributes, e.g. units, or the DifferenceCompositor that calculates the difference between two datasets. 


## 2. Generating the enhancement
IMPORTANT! The enhancements should be edited first via the `generic.yaml` file. Any new composite has to be created on this file, even though each different satellite will have a specific file, like for `seviri.yaml`. The enhancements are the only case where both files are relevant. All the different types of enhancements are listed here [Enhancements](https://satpy.readthedocs.io/en/stable/enhancements.html). 


## 3. Check the results 
Check for errors or warnings on the trollflow2 service `LOG` file. The most common type of errors are the following:
* Missing a resampling 

* 

***


