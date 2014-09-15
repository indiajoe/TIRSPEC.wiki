[FAQuesitonLists]: https://github.com/indiajoe/TIRSPEC/wiki/FAQ#frequently-asked-questions-faq "List of FAQs"
## Frequently Asked Questions (FAQ) ##

1. [How to give Regular Expression input for the Flats/Argon?][flatregex]
2. [Pros and Cons of Cross Dispersed spectrum][XdispSpec]

[flatregex]: https://github.com/indiajoe/TIRSPEC/wiki/FAQ#1-how-to-give-regular-expression-input-for-the-flatsargon  "Flat Regex"
### 1. How to give Regular Expression input for the Flats/Argon? ###
A typical input request by the pipeline for selecting flat is shown below.
> "Enter regular Expression for the flat of filters ('JOS', 'G','L2')(default: .\*Continu.\*)"

It is asking user for the regular expression to find out the flats for this filter setup (JOS,G,L2).
Typically we name spectroscopic flats with "Continuum" filename. (Argon lamp spectra with "Argon" filename).
Hence when you give `.*Continu.*` to select filenames which match that regular expression.
The code will pick all the files observed in same filter setup which has "Continu" string in it.

But usually we don't want Continuum flats taken for other objects in same filter also to be included. That is why there is an option to give a range of filenumbers. Open SlopeimagesLog.txt of that night and find out the range of filenumbers correspond to this source. After that, you can give the lower limit and upper limit of filenumbers along with `.*Continu.*`

For example   `.*Continu.* 220 330`
Will select all the files which has the string "Continu" in it, and filenumber in the range 220 to 330, and also same filter configuration.

[Back to Top][FAQuesitonLists]
[XdispSpec]: https://github.com/indiajoe/TIRSPEC/wiki/FAQ#2-pros-and-cons-of-cross-dispersed-spectrum  "XDispersed Mode"
### 2. Pros and Cons of Cross Dispersed spectrum ###
You have to use short slits for YJ and HK cross dispersed mode. (slit names starting with S).

Advantage : 

1. You get better wavelength coverage. See the wavelength coverage table in the webpage.
2. Simultaneous coverage of both orders of spectrum.

Disadvantage: 

1. Net throughput is less by a factor of 3. So one will have to give more exposure time for good S/N ratio than single order mode. If magnitude is less than ~7, then S/N will not be a problem.

[Back to Top][FAQuesitonLists]