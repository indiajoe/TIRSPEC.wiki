In this page we will guide you through an example of on how to run the photometry pipeline.

We will do photometry of Standard stars in AS40 field of Hunt et al 1998. You can download the data from here : 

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



