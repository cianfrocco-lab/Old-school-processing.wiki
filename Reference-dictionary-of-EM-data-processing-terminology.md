[[Home]] > [[Reference dictionary of EM data processing terminology]]

##Reference dictionary of EM data processing terminology

[[A|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#a]] [[B|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#b]] [[C|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#c]] [[D|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#d]] [[E|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#e]] [[F|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#f]] [[G|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#g]] [[H|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#h]] [[I|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#i]] [[J|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#j]] [[K|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#k]] [[L|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#l]] [[M|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#m]] [[N|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#n]] [[O|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#o]] [[P|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#p]] [[Q|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#q]] [[R|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#r]] [[S|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#s]] [[T|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#t]] [[U|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#u]] [[V|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#v]] [[W|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#w]] [[X|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#x]] [[Y|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#y]] [[Z|https://github.com/temproconsulting/EM-processing-master/wiki/Reference-dictionary-of-EM-data-processing-terminology#z]]




***

##B
#####B-factor
While B-factor has a definition in X-ray crystallographic refinements, in electron microscopy, B-factor refers to relative weight of information within images/3D models of your data. Specifically, high resolution information is *down weighted* relative to the low resolution information.

An example of this information 'fall off' are SAXS curves, as low resolution information is more intense than the high resolution information.

This means that high resolution information needs to be re-weighted relative to the low resolution information for structures higher than 15 Angstroms resolution. Relion takes this into account during [[post processing|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-post-processing]].

To read more about this topic, check out [[Fernandez et al. 2008 J. Struct. Biol.|http://www.ncbi.nlm.nih.gov/pubmed/18614378]].

#####Band-pass filter
While there are different types of filtering (low vs. high pass filtering), there is also a band-pass filter. This type of filter combines both low AND high pass filters into a single step. Band-pass filtering is useful for aligning particles for 2D or 3D analysis because it removes high resolution noise through the low pass filter, while also removing large scale features that are larger than your particle with the high pass filter (e.g. stain/ice variations).

##C
#####Contrast transfer function (CTF)
The contrast transfer function

##D
#####Defocus

##E
#####Eigenvector
#####Euler angles

##F
#####Fourier shell correlation (FSC)

#####Fourier space

##G
#####Gold standard FSC

##H
#####High-pass filter

##I
#####Image classification

#####Isosurface

##L
#####Local resolution

#####Low-pass filter

##M
#####Modulation transfer function (MTF)

##N
#####Negative B-factor

##O
#####Orthogonal tilt reconstruction (OTR)
##P
#####Pixel size

#####Pixel size (detector)

##R
#####Random conical tilt (RCT)
#####Reference-free 2D classification
#####Refinement

##S
#####Single particle

#####Spatial frequency

##T
#####Threshold
