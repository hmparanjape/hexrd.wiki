# Introduction

Launch hexrd GUI by typing `hexrd gui` in the command line. The GUI has several tabs. Each tab controls an aspect of the diffraction measurement - material props, data I/O, detector parameters etc.  

Follow Material > Reader > Detector tab order when visualizing data.  

**Protip**: Hit enter after changing/entering data in any text field. Otherwise it wont take effect.  

# Material Properties  
![hexrd material tab](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/1.png)  

First provide the material parameters.  
1. A library of some common materials is available. Select a material from the library.  
2. Otherwise, create a new one. Give it a name.  
3. Provide space group etc. You need to find this information from publications or [material property databases](http://materials.springer.com/).  
4. Provide lattice parameters  
5. Provide beam energy.  

![hexrd material load menu](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/2.png)

You can save the material properties to a file or load from a file using the Materials menu.

# Data Reader  
![hexrd reader tab](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/3.png)  
6. A ge2 file generally contains multiple frames (each corresponding to an omega rotation). Select to visualize a single frame or several of them. Often times, selecting _multiframe_ along with _max over all frames_ is useful for visualization/checking saturation etc.  
7. Select a dark file to subtract background. Make sure _dark image file_ dropdown option is selected.  
8. Select one/several GE2 data files. Hit Load.  
9. After everything is loaded, the list of files should appear here. At this point, something (rings/spots/noise) should be visible in the image area on the right.  

# Detector Parameters  
![hexrd detector tab](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/5.png)  
10. Enter detector parameters here. You should have this from the log file or calibration or from beamline scientist.  

![hexrd detector load menu](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/4.png)  
You can save or load detector data from a file too. The _polar rebinning_ option is for caking the data (2D → 1D).  

# Viewing Images  
![hexrd canvas](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/6.png)
11. Change Min and Max thresholds to change the contrast of the data.  
12. Main image area  
13. Controls - zoom, pan, zoom out etc.  

![hexrd canvas large](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/7.png)  
14. _Show Rings_ option superimposes rings calculated from the Bragg's Law. For reliable material properties and a well-calibrated detector, the rings should superimpose on the spots.  
You can closely examine the pattern by zooming in.  
