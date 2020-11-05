![NucDetect Logo combined with text reading "NucDetect"](https://github.com/SilMon/NucDetect/blob/master/Nucleus/gui/banner_norm.png)
# What is NucDetect?
NucDetect is a Python package that is designed to identify the typical protein foci which which can be observed after DNA double strand breaks (such as γH2AX foci). It uses fluorescence images (in the rgb color space) to to identify and quantify the nucleus and foci on both the red and green channel. After analysis, the results can be either obtained as table or as image with marked foci. The results are also statistically analysed (comparison of foci distribution to poisson distribution, analysis of the teh focus number and intensity). If the automatic detection of foci is not accured, the user can manually modify the results to add missing foci, merge oversegmented nuclei or remove falsely identified nuclei and/or foci.

## How does it work?
NucDetect will use a convolutional neural network (CNN) for both nucleus and focus detection. However, in the current state, only a classical detection approach is implemented.

### What is the structure of the CNN?
This will be decided after the generation of the training data and further testing.
### How is the CNN trained?
The CNN will be trained with data obtained from manually modified automatic detection. This means a classical algorithmic approach is used for nucleus and focus detection, which will be then manually modified to correct errors such as oversegmented nuclei, missing foci et cetera. The so generated data will be then used to train the CNN to obtain higher detection accuracy than a classical image processing approach.

### Main Window
![Main Window](https://github.com/SilMon/NucDetect_Additional_Data/blob/main/WIKI/main_window.png)
