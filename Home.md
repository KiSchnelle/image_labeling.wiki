# Welcome to the image_labeling wiki!

## This tool enables easy labeling of images(png) for sorting f.e. datasets for machine learning projects.

It support multiple users and saves results in a $username.pickle file.

**!! PIL must be usable in the python enviroment, by f.e installing pillow in anaconda. !!**


## How to use.
### First setup the variables inside the setting all the variables section of the python file.

Paths can be given Path("$path"). Windows paths are added with / instead of \, same as in Linux.

The number of labels is in theory unlimted, though at some point it will probably destroy the apperance, but i guess you probably wont need more then a handful of labels anyway.


### Start the GUI
To start the gui just run the script. The startup will look like this:

![start](https://user-images.githubusercontent.com/57074573/89474428-df961a80-d785-11ea-9586-bfa07aa33a2b.PNG)

Press on user to create or load a user.

**!!! If adding new image folders, a new result folder has to be used. !!!**


### Rating
After having loaded a user you can now select a image folder in the dropdown menu for the current image folder, a listbox with the contining files will open, clicking on one of it will open the image and display the image path below it.

![Unbenannt](https://user-images.githubusercontent.com/57074573/89474959-4e27a800-d787-11ea-927d-359c1b713752.PNG)

Rating can now be done by pressing the label button or using the keyboard number buttons, going from left to right and starting with 1.
The next image can be chosen by clicking on in in the listbox or using the previous, next button, or using the left and right arrow keys respectivly.

The print result button will print the current result dictionary.
Results are given in the following.
`{image_folder_path: {image_path: label}}`

### Saving and re-loading
Work can be saved and continued at any given time by just using the save option under User. To continue at a later time just restart the GUI and load the user. Already rated images will show the current rating. Rating can also be changed at any given time.


### Loading results
Results are stored inside the pickle files. To load them in another project or post-process them simply do:
1. `import pickle`
2. `with (path_to_pickle_file).open("rb") as inp:`
3. `result_dict = pickle.load(file=inp)`
