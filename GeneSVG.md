[GeneSVG](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG) is a collection of scripts that generate graphical representations of gene clusters in vector graphics.
For the time being only the [cds2svg.py](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/cds2svg.py) script is functionnal.
# cds2svg.py
This [script](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/cds2svg.py) creates a graphical output of a gene cluster in vector graphics. It is launched from the command line, in the directory where your input file is (if you have problems with this, take a look [here](https://opentechschool.github.io/python-beginners/en/getting_started.html), in the "Running python files" section).

    python cds2svg.py filename.cds

The input file is a table containing a list of the genes to be represented, and the name of the organism. The list elements are separated by semicolons (;), and represent the start position, stop position, name and strand orientation. The positions serve to evaluate the length of coding sequences (in base pairs) as well as the distance between them. I have assigned the ".cds" filetype for clarity.
An [example input file](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/aliivibrio.cds) can be:

    A. salmonicida LFI1238
    257294;258475;hemY;reverse
    258472;259686;hemX;reverse
    259699;260445;hemD;reverse
    260447;261382;hemC;reverse
    261640;264150;cya
    264252;266456;uvrD

The output file will have the same name as the input file, with ".svg" as an extension. Using the file above as input, it will look like this:
![aliivibrio.png](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/aliivibrio.png)

You can then edit it in your favorite program (here i just exported the [svg file](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/aliivibrio.svg) as a [png image](https://github.com/MarieJoseeHH/python-bioinformatics/blob/master/GeneSVG/aliivibrio.png) from [Inkscape](https://inkscape.org/en/)).

Note: the genome of _Aliivibrio salmonicida_ used in this wiki is available [here](https://www.ncbi.nlm.nih.gov/nuccore/FM178379.1).
