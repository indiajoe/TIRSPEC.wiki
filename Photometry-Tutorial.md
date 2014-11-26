In this page we will guide you through an example of on how to run the photometry pipeline.

We will do photometry of Standard stars in AS40 field of Hunt et al 1998. You can download the data from here : [TIRSPECTutorialData.tar.gz](https://drive.google.com/file/d/0B7lhjArL8VfLVTdCWGZSVHpYakk/view?usp=sharing)

Extract the tar.gz file and keep your night in some location. Say `~/TIRSPECdata/`

>$ ls ~/TIRSPECdata/
>
>   20140212/

Also download and extract the latest version of the tirspec pipeline from [here](https://github.com/indiajoe/TIRSPEC/tarball/master) .

All the codes you need for pipeline are in `CodesForUser/` directory in the downloaded pipeline tar ball.
You can copy and rename the _TIRSPECscript.conf_ file to _~/TIRSPECdata/TIRSPECscript_AS40.conf_
This will help you later find the configuration file you used for this particular reduction.

Open _TIRSPECscript_AS40.conf_ in your favourite text editor and edit the following lines in it.

>OUTPUTDIR= Photometry_of_AS40

>OUTPUT= TIRSPECPhotometry_Of_AS40.txt

Now, you are ready to run the pipeline. We will be reducing AS40 images in _20140212_ directory. 
You can open the file `20140212/SlopeimagesLog.txt` to see the list of images we will be reducing.

You have to run the pipeline code from the directory which contains directory of nights.
>$ cd ~/TIRSPECdata/

Run the `TIRSPECdataReduction.py` in this directory with _TIRSPECscript_AS40.conf_ as the first argument.
>$ TIRSPECdataReduction.py  TIRSPECscript_AS40.conf

You should see a following output, requesting you to enter the list of tasks to run

    ___________._____________  _______________________________________  
    \__    ___/|   \______   \/   _____/\______   \_   _____/\_   ___ \ 
      |    |   |   ||       _/\_____  \  |     ___/|    __)_ /    \  \/ 
      |    |   |   ||    |   \/        \ |    |    |        \     \____
      |____|   |___||____|_  /_______  / |____|   /_______  / \______  /
                           \/        \/                   \/         \/ 
    
                                              Data Reduction Pipeline...
    
    ----------
    IMP: All outputs of this run will be written to the directory /mnt/sdb1/ReCreatedDataTIRSPEC/IRAS06068_Reduction
    
    WARNING : Output directory /mnt/sdb1/ReCreatedDataTIRSPEC/IRAS06068_Reduction already exists.
     Everything inside it will be overwritten. Be warned...

     Very Very Important: Backup your files first. Don't proceed without backup.
    
     ---------------- Welcome to TIRSPEC ESC[91m Photometry ESC[0m Script --------------- 
    
    Enter the Serial numbers (space separated if more than one task in succession) 
    
    0  Backup files in current directory to ../DataBackup
    
    1  Selection of object frames, Flats/Sky/Argons to reduce 
    
    2  Manually inspect and reject object images by displaying one by one to classify 
    
    3  Manually inspect and reject Flats/Sky/Argons by displaying one by one
    
    4  Combine images in a Dither [,subtract sky], apply Flat Correction and Bad pixel interpolation
    
    5  Align and combine combined images of each Dither in Photometry data 
    
    6  Make the list of images, Images4Photo.in to do Photometry 
    
    7  Select Stars and Sky region of the field on first image 
    
    8  Create Sextracter config file & coordinate output of first image in this directory 
    
    9  Do Photometry 
    
    --------------------------------------------------------------- 
    
    Steps you have already finished : Nothing...
    Enter the list : 

Here we shall start with the first task 1

    Enter the list : 1

    RUNNING TASK:1  Selection of object frames to reduce 

    Enter the directories to analyse (default: 20140212) :    

Here we enter all the directories your target source was observed in comma separated format.
Right now we have only one night data

    Enter the directories to analyse (default: 20140212) : 20140212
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

    Enter Regular Expression to select the objects from all dirs: .*AS40.*

    Working on night : 20140212
    Below in addition to regexp, if needed you can enter the starting and ending filenumbers separated by space also.
    Enter Regular Expression for the flat of filters ('H', 'OPEN', 'OPEN') (default: .*AS40.*) : 

Now it will ask for the regular expression to find the flats of each filter one after other.
It will ask you for all the filters your source was observed in each night.
You can either use the target frames itself for flat fielding, or in this tutorial we shall use separately observed twilight flat frames.

    Enter Regular Expression for the flat of filters ('H', 'OPEN', 'OPEN') (default: .*AS40.*) : *.Flat.*
    Enter Regular Expression for the flat of filters ('J', 'OPEN', 'OPEN') (default: .*AS40.*) : *.Flat.*
    Enter Regular Expression for the flat of filters ('KS', 'OPEN', 'OPEN') (default: .*AS40.*) : *.Flat.*
    Edit, save (if required) and close the Flat/Argon/Sky list associations for this night :20140212
    Press Enter to continue...

