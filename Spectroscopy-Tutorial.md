#Spectroscopy Tutorial

In this tutorial we shall reduce a sample spectrum of a bright star.

The flowchart below shows the main steps involved in spectroscopic reduction. Each step is split into a sequence of tasks. The steps with smiley face need human interaction to run. 
![Spectroscopy-pipeline-flowchart](https://indiajoe.github.io/TIRSPEC/Pipeline/imgs/SpectroscopyPipeline.png)

##Obtaining Data

We will do spectroscopy of two spectroscopic standard stars. You can download the data from here : [TIRSPECTutorialData.tar.gz](https://drive.google.com/file/d/0B7lhjArL8VfLRTZpNENRMUpraEU/view?usp=sharing)

Extract the tar.gz file and keep your nights in some location. Say `~/TIRSPECdata/`

>$ ls ~/TIRSPECdata/
>
>   20131102/  20140212/

Also download and extract the latest version of the tirspec pipeline from [here](https://github.com/indiajoe/TIRSPEC/tarball/master) .

All the codes you need for pipeline are in `CodesForUser/` directory in the downloaded pipeline tar ball.

Extract the `CodesForUser/data.tar.gz` and keep `LampRepo/` directory in some convenient location. We shall keep it in `~/TIRSPECdata/` directory itself for this tutorial.

##Editing the .conf file

We shall first reduce the K band single order spectrum of HIP7918, a G2V star.
You can copy and rename the _TIRSPECscript.conf_ file to _~/TIRSPECdata/TIRSPECscript_HIP7918.conf_
This will help you later find the configuration file you used for this particular reduction.

Open _TIRSPECscript_HIP7918.conf_ in your favourite text editor and edit the following lines in it.

>TODO= S  
>OUTPUTDIR= Spectroscopy_of_HIP7918

>ARGONDIRECTORY= LampRepo

If you don't have emacs installed on your machine, you can also change the following line to your favourite editor. (See [FAQ](https://indiajoe.github.io/TIRSPEC/Pipeline/FAQ/#5-how-do-i-specify-my-favourite-text-editor) for more examples)

>TEXTEDITOR= "vi"

Now, you are ready to run the pipeline. We will be reducing HIP7918 spectrum in _20131102_ directory. 
You can open the file `20131102/SlopeimagesLog.txt` to see the list of images we will be reducing.

##Starting the pipeline

You have to run the pipeline code from the directory which contains directory of nights.
>$ cd ~/TIRSPECdata/

Run the `TIRSPECdataReduction.py` in this directory with _TIRSPECscript_HIP7918.conf_ as the first argument.
>$ TIRSPECdataReduction.py  TIRSPECscript_HIP7918.conf

You should see a following output, requesting you to enter the list of tasks to run

    ___________._____________  _______________________________________  
    \__    ___/|   \______   \/   _____/\______   \_   _____/\_   ___ \ 
      |    |   |   ||       _/\_____  \  |     ___/|    __)_ /    \  \/ 
      |    |   |   ||    |   \/        \ |    |    |        \     \____
      |____|   |___||____|_  /_______  / |____|   /_______  / \______  /
                           \/        \/                   \/         \/ 
    
                                              Data Reduction Pipeline...
    
    ----------
    IMP: All outputs of this run will be written to the directory /home/joe/TIRSPECdata/Spectroscopy_of_HIP7918/
    
    Created directory :/home/joe/TIRSPECdata/Spectroscopy_of_HIP7918/
    
     Very Very Important: Backup your files first. Don't proceed without backup.
    
     ---------------- Welcome to TIRSPEC Spectroscopy Script --------------- 
    
    Enter the Serial numbers (space separated if more than one task in succession) 
    
    0  Backup files in current directory to ../DataBackup
    
    1  Selection of object frames, Flats/Sky/Argons to reduce 
    
    2  Manually inspect and reject object images by displaying one by one to classify 
    
    3  Manually inspect and reject Flats/Sky/Argons by displaying one by one
    
    4  Combine images in a Dither [,subtract sky], apply Flat Correction and Bad pixel interpolation
    
    5  Give Spectrum pair subtraction input 

    6  Extract wavelength calibrated 1D spectra from image 
    
    --------------------------------------------------------------- 
    
    Steps you have already finished : Nothing...
    Enter the list :  

### Task 1 (Selection of frames to reduce)
Here we shall start with the first task 1  (You can also give all the tasks `1 2 3 4 5 6` together, but for this tutorial we shall run one at a time.) 

    Enter the list : 1

    RUNNING TASK:1  Selection of object frames to reduce 

    Enter the directories to analyse (default: 20131102,20140212) :

Here we enter all the directories your target source was observed in comma separated format.
Right now we have only one night data

    Enter the directories to analyse (default: 20131102,20140212) :20131102
    ----------
    For Regular Expression rules See: http://docs.python.org/2/howto/regex.html#regex-howto
    Some examples of typical input are shown below
     .*M31.*   is the regular expression to select all the filenames which has "M31" in it.
     .*M31.*sky.*   is to select all the filenames which has both "M31" and then "sky" in it.
    While selecting Argon, Flat etc, you can give a range of filenumbers to uniquely choose specific files
     .*Continu.* 140 190   is to select all filenames of _same_ filter which has "Continu" in it and has a filenumber in the range of 140 to 190
    ----------
    Enter Regular Expression to select the objects from all dirs:

This is the stage where it asks for the regular expression to find your target filenames

    Enter Regular Expression to select the objects from all dirs: .*HIP7918.*

    Working on night : 20131102
    Below in addition to regexp, if needed you can enter the starting and ending filenumbers separated by space also.
    Enter Regular Expression for the flat of filters ('K', 'G', 'L1') (default: .*Continu.*) : .*Continu.* 87 93

Now it will ask for the regular expression to find the flats of each filter order one after other.
It will ask you for all the filter orders your source was observed in each night.
You can choose the Continuum frames observed immediately after the target source as shown above. The last two numbers are the ranges of the filenumbers to choose Continuum files. Ranges does not have to be very accurate, pipeline will automatically choose the subset from the range which matches the filter of your source.

Similarly it will also ask for the Argon files to use for wavelength calibration. For maximum accuracy, it is advised to use the Argon taken immediately after the source, you can give the same filenumber constrain you gave for Continuum.

    Below in addition, if needed you can enter the starting and ending filenumbers separated by space.
    Enter Regular Expression for the Argon of filters ('K', 'G', 'L1') (default: .*Argon.*) : .*Argon.* 87 93


    Edit, save (if required) and close the Flat/Argon/Sky list associations for this night :20131102
    Press Enter to continue...

After you press enter, it will open a text file with first column containing your target filenames and the remaining columns the associated flat frames which will be used.

You can close this file and the pipeline will continue to execute the remaining tasks, The file table is shown at this stage just so that you can verify everything is proceeding as you expected. If you feel like changing something, before closing, make the changes and save the file.

At the end of each run of pipeline it will print 

    All tasks over....Enjoy!!!
