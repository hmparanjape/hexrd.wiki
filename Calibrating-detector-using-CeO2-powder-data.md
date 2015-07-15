# Calibration
1. Follow basic instructions on the [Basic Usage](https://github.com/hmparanjape/hexrd/wiki/Basic-usage) page. Launch hexrd GUI.
2. Materials tab: Select CeO2 as the material from the dropdown. Enter appropriate beam energy.
3. Reader tab: Load CeO2 calibration datasets and darks that you collected.
4. Detector tab: Provide an initial guess for x-center, y-center and (sample to detector) distance. Check that the guesses are close to the actual values by plotting rings. Calculated rings should be pretty close to the actual rings.
5. Select _Direct fit_ and click _Run fit_. Wait for it to finish.
6. Note down/save the calibrated detector parameters.

Tips: Sometimes it is helpful to constrain some of the parameters by unchecking the box next to them. You can gradually increase the number of parameters that you fit.  

If you are calibrating using multiruby, there is a slightly [different procedure](https://github.com/praxes/hexrd/blob/master/share/calibrate_from_single_crystal.ipynb).
