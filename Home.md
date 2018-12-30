![NucDetect Logo combined with text reading "NucDetect"](https://github.com/SilMon/NucDetect/blob/master/Nucleus/gui/banner_norm.png)
# What is NucDetect?
NucDetect is a Python package that is designed to identify the typical protein foci which which can be observed after DNA double strand breaks (such as γH2AX foci). It uses fluorescence images to to identify and quantify the nucleus and foci on both the red and green channel. The results can be either obtained as image with marked nuclei and foci, as .csv file or both. The results can be also printed into the console for easy use with other programs.

## How does it work?
NucDetect uses an algorithmic approach for the identification of both the nuclei and foci. Thereby, following steps are performed:

1. Thresholding of each channel. Thereby, two different approaches are used for nuclei and foci: Whilst the nuclei (which are assumed to be found on the blue channel) is thresholded using the Triangle Thresholding Method, both foci channel are thresholded used a local thresholding method based on each individual nucleus to identify foci whilst ignoring unspecific noise.
1. Calculation of euclidean distance maps of each channel
1. Determination of local maxima
1. Labeling of the determined maxima
1. Use of the labeled maxima as seeds for watershed transformation. This is needed to segment falsely clustered nuclei. This can occur if two or more nuclei are in close proximity to each other
1. Assignment of identified foci to the individual nuclei. This step determined the intersection of each foci area with all nuclei, to figure out if the foci is either fully enclosed by the given nucleus, partially enclosed or not enclosed at all
1. Determination and elimination of oversegmentation: Sometimes watershed transformation leads to an oversegmentation of a nucleus. This step is needed to account for that by identifying and merging oversegmented nuclei. The oversegmentation is thereby determined by the size of the identified nuclei and the proximity to other nuclei.

## How can I use NucDetect?
NucDetect can be easily used by importing the `Detector` class and providing images to it:

    det = Detector()
    key = det.load_image(url_to_image_file, names=("DAPI", "APC", "FITC"))

The key variable is thereby important to obtain the results of the provided image, the parameter `names` is simply used to rename the channels in the output file.

To start the image analysis, a simple call to

    det.analyse_images()

suffices. The results of the image anaylsis can be obtained on two ways. If one prefers or needs a visual representation of the identified foci, one simply can call

    det.show_result_image(key)  # key is used to identify the image

to show the image or

    det.save_result_image(key) # key is used to identify the image

to save the result image to file.

A table containing the data of the image analysis can be obtained either by 

    det.show_result(key)  # Prints the table formatted to the console

or by
    
    det.create_ouput(key)  # Saves the table to file