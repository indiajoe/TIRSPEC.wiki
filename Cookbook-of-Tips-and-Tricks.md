# Tips and Tricks

###1)  List all the observations done so far on a particular object###
Say, you are looking for a source with keyword M31 in it. 

Running all the following commands standing in directory containing all the night's raw data.

Following command will list details of all observations which has the keyword M31.

`grep M31 201*/SlopeimagesLog.txt`

If you suspect, some nights the name used might be Andromeda instead of M31, you can combine all the keywords in grep as shown below.

`grep 'M31\|Andromeda' 201*/SlopeimagesLog.txt`

Once, you have all the list related to observation of your source, one can use the power of pipes in gnu/linux to extract out the details just you want.

Some examples are given below.

* List directories containing M31 observations: `grep M31 201*/SlopeimagesLog.txt | cut -b -8 | uniq`

* List directories containing M31 observations along with number of image frames in that night: `grep M31 201*/SlopeimagesLog.txt | cut -b -8 | uniq -c`

* List only spectroscopy observations of M31: `grep M31 201*/SlopeimagesLog.txt | grep ' G [LS]'`

* List only Imaging observations of M31: `grep M31 201*/SlopeimagesLog.txt | grep -v ' G [LS]'`


