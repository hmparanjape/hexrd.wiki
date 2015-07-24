# Using GUI

This is easier to use. Good for a few datasets. See CLI method for batch processing.

![hexrd Binning dialogue](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/8.png)

1. Load the data by following [basic usage](https://github.com/hmparanjape/hexrd/wiki/Basic-usage) instructions. Make sure you used _max over all frames_ option in the reader.
2. In the Detector dropdown menu, choose _Polar rebinning_.
3. Select _Standard_ from the method dropdown. Check _Corrected_. Set rho subdivisions to 1000. Eta subdivisions to 1. Click _Run_.
4. Close the log window once the binning is done. A window should pop up with the results.
5. Export the data by clicking export or save a PNG file by clicking on the Save icon.
6. Close the binning dialogue first. Then close the plot window.

![hexrd binned image](https://dl.dropboxusercontent.com/u/4101760/hexrd_howto/9.png)

# Using command line
**Note**: This is currently only in the [dev version](https://github.com/hmparanjape/hexrd).  
1. Create a project dir. Create a config file as in the [example](https://gist.github.com/hmparanjape/13aebfebacdceed3e2a8#file-example_config_caking-yml). Copy detector and material files to the dir.  
2. Run `hexrd cake-data config_file.yml`  
3. The program will run and save two-theta vs. intensity data and a GE2 file with _max-over-all-frames_ intensity data.  

Tip: The YAML file can have multiple analyses with different names. Great for batch processing.