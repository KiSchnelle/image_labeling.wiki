# Welcome to the image_labeling wiki!

## This tool enables easy labeling of images(png) for sorting f.e. datasets for machine learning projects.

It support multiple users and saves results in a $username.pickle file.

!! PIL must be usable in the python enviroment, by f.e installing pillow in anaconda. !!


## How to use.
### First setup the variables inside the setting all the variables section of the python file.

Paths can be given Path("$path"). Windows paths are added with / instead of \, same as in Linux.

The number of labels is in theory unlimted, though at some point it will probably destroy the apperance, but i guess you probably wont need more then a handful of labels anyway.

### Start the GUI
To start the gui just run the script. The startup will look like this:
![start.png](images/start.png)
