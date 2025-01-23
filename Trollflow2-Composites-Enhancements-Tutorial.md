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

The order and indentation, as usual, have a big impact. For example, if the channel order is different, the final image may be altered, since the order should follow RGB (we are basically telling the program which channel gets assigned to red, which to green and which to blue). 

> If the indentation is not correct, the usual error displayed mentions a line that either has `/t` or `/n`. 

## 2. Generating the enhancement
IMPORTANT! The enhancements should be edited first via the `generic.yaml` file. Any new composite has to be created on this file, even though each different satellite will have a specific file, like for `seviri.yaml`. The enhancements are the only case where both files are relevant.

![Captura desde 2025-01-21 10-31-07](https://github.com/user-attachments/assets/d5d9f092-34af-4c0e-b360-b1c7376140e5)

All the different types of enhancements are listed here [Enhancements](https://satpy.readthedocs.io/en/stable/enhancements.html). Some of the common enhancing methods are: stretching, histograms, gamma correction, etc.  
The common practise for this type of enhancements is to adjust the intensity of it through key arguments, or what is known as kwargs.

IMPORTANT! The standard_name of the composite should be the same across all files.  
The tag name assigned to the composite, like in this case "natural_color_default" can be any name. Instead, the standard_name: 'natural_color' is the one that has to be conserved. 

## 3. Check the results 
Check for errors or warnings on the trollflow2 service `LOG` file. The most common type of errors are the following:

* Missing a resampling. This could be due to a number of reasons, for the case of wanting to generate 'geo_color' for example, refer to this issue: [Trollflow2 Issue 211](https://github.com/pytroll/trollflow2/issues/211)

* A composite stated in the Trollflow2 config file is not generated, and a warning message appears: the dataset is not available. This is mainly due to the standard_name of a composite not being the same across all files, or the new composite is missing in the composites and enhancement configuration files, respectively. 

_Tutorial by @martabalague99_
