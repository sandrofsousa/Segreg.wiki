# Using the Segreg plugin

Welcome to the Segreg wiki!

This short tutorial will conduct new users on how to use the plugin for the first time.

**Before installing**, make sure you have allowed experimental plugins in QGIS settings, this can be done by clicking on `Show also experimental plugins` on the following path:  
```
Plugins → Manage and install plugins → Settings
```
After installed, the plugin will be available at **Vector menu**.

<img src="http://i.imgur.com/FP1lxr4.png" height="200">  

### Step 1. Select Attributes - **Required**
After importing a valid shapefile (with a projected CRS), select the attributes (groups) and data ID field as desired clicking on `Confirm Selection`, this process will populate internal variables to use this fields values to compute the measures.
<img src="http://i.imgur.com/H789UzG.png" height="700">  
Select the attributes and confirm before moving to the next tab.

### Step 2. Compute population intensity - Optional
Run the population intensity for a spatial version of the results. Select the weight method and bandwidth in meters for neighborhood weighting.
If the population intensity is computed (clicking on `Run intensity`), these results will automatically be used as input for calculating the measures.
If a non-spatial version is desired, just ignore this step (leaving it empty) and go to the next tab.

<img src="http://i.imgur.com/QYHEVfm.png" height="300">

### Step 3. Select Measures
Select the measures desired and click `Compute measures`

The complexity of dependencies between local and global variables is handled internally, select the measures according to how you want to see the results.  
<img src="http://i.imgur.com/ljk3VxP.png" height="700">  
A success message will be displayed at the end of the process.  
<img src="http://i.imgur.com/c5pQTqL.png" height="300">

### Step 4. Select output file
Select the name and local directory for saving the results. The global values will be saved on a separated file in the same directory with the name ending by `_global.txt`

By checking `Add result to canvas`, a new shapefile using the same name will be created including data from the input layer and the results from measures.

<img src="http://i.imgur.com/R1eluZ9.png" height="300">

Differently from the CSV files, the new layer is created on the memory only, so make sure you save it before closing QGIS.
  
<img src="http://i.imgur.com/LH9xvFe.png" height="250">

The content of the layer is the same from the CSV file, it can be checked by selecting `Open Attribute Table` on QGIS.

<img src="http://i.imgur.com/srTb2ZI.png" height="500">

### Output file with results (csv)
The output is compounded of two files, one containing the local results and a second one with the global measures. The number of columns will vary according to the measures selected for compute. The first columns are made of ID, x/y coordinates and the selected groups, the other columns can be:
- intens_0: The populational intensity for group 0 (selected groups)
- iso_00: Isolation of group 0 to itself
- exp_01: exposure of group 0 to group 1
- dissimil: Dissimilarity index for each locality (e.g. census tract)
- entropy: Entropy index for each locality
- indexh:  H Index for each locality

<img src="http://i.imgur.com/iviS7nY.png" height="200">  


**Global results** will be displayed on a similar way (according to what was selected for compute), but with each measure as a single value in the following layout:  
<img src="http://i.imgur.com/s7BfBvP.png" height="300">  

For Isolation/Exposure, results are displayed as a matrix with all groups combined:
```
0, 0 = isolation index of group 0
0, 1 = exposure index of group 0 to 1
```

The shape of the matrix is based on the number of groups, e.g.: 2 groups will result in a matrix of 2 x 2 values as in the previous picture:
```
[ [G0,G0    G0,G1]
  [G1,G0    G1,G1] ]
```

### Additional info
Report bugs to https://github.com/sandrofsousa/Segreg/issues

Make sure to be always running the latest version, you can check the latest version from the Github repository looking at the information `Latest commit` and on QGIS plugin repository.

Disclaimer: This plugin is experimental and can be unstable, also, the results are not guaranteed.