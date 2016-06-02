# Multi-Dimensional Analyzer
MDA is a program that analyses mutlidimensional data. 
## File menu
Upon starting the application, only the menubar should be visible

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/File-menu.png)

### Input 
In the current version, data can be loaded from an ASCII file. In the future, json and fits inputs will be available as well. An example input file is shown below

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/input.png)

We have included mock [https://github.com/KrTis/Astro-utilities/blob/master/wiki/sample.dat](data) and [https://github.com/KrTis/Astro-utilities/blob/master/wiki/test_limit.dat](limits) in the "wiki" folder.
After the file has been opened, upper and lower limits to the data can be easily set. Also, deleting a column's name deletes it from the output plots as well. Column names can also be written in latex with dollar signs `$..$`. Also, one can set an offset (e.g. to remove the MCMC burn-in phase).

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/start-screen.png)

## Saving limits
Limits can be saved or inserted from the file-menu. They are written in a file of the form (values are to be separated by `:` )

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/limits.png)

### Properties
Plot properties can be set by clicking on the "Properties" in the File menu.

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/properties.png)

## Running and output
Before running a program, output folder can be chosen from the file menu (default folder is named "results"). Analysis can be run by clicking "Run" in the main menu. The resulting folder is filled with Histograms.png and various 2D slices (black line: 1 sigma, gray line: 2 sigma) of the data. Also an image with fit outputs is produced, along with results tabulated in a tex file.

![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/results/Histograms.png)
![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/results/chi2.png)
![](https://github.com/KrTis/Astro-utilities/blob/master/wiki/results/report.png)
