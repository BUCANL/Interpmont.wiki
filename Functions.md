[[_TOC_]]

# Introduction  
This plugin uses a multitude of functions and their descriptions can be found below.
You can find more information about the particular inputs and outputs as well how to call the function in  the function help descriptions found by running the help command:

```matlab
help function_name
```

# Function Layout  
The functions used in this extension can be summarised into three parts:
1. Interpret Reference
2. Interpret Montage
3. Warp Locations    

Each part consists of two functions one to create the GUI and accept the inputs and the other which preforms the interpretation.

*** 

![interp_mont_function_chart](/uploads/c3f5bf1628762db162d5f61df8f44514/interp_mont_function_chart.png)

*** 
**eegplugin_interp_mont**
*  EEGLAB plugin for interpolating data to locations found in coordinate file recognised by readlocs.  

**pop_interp_mont**
* Collect inputs for interpmont. Interpolate current data to coordinates from a specified coordinate file.

**interp_mont**
*  Interpolate current data to coordinates from a specified sfp file.

**pop_interp_ref**
*  Collects inputs for interpref.  

**interp_ref**
* This function reads coordinate files and interpolates data to these locations from the currently loaded data in EEGLAB. The average of the interpolated channels is then calculated and subtracted from each of channels in the currently loaded data in EEGLAB (Then the interpolated channels are removed) 

**pop_warp_locs**
*  Collect inputs for warplocs. Interpolate current data to coordinates from a specified coordinate file.

**warp_locs**
*  Description  