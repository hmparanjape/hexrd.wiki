1. Grab [example config file](https://gist.github.com/hmparanjape/d5ff45d28176596fe9a0#file-example_config_reconstruction-yml). Also get appropriate detector and material files (or save them from hexrd GUI).
2. Index orientations - `hexrd find-orientations config_file.yml`
3. Fit grains - `hexrd fit-grains config_file.yml`

Look for analysis_name/grains.out for the grain data.
