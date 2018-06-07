[[Home]] > [[Getting started]] > [[Converting between file types]]

As you will quickly notice, there are a variety of file types that are used interchangeably within electron microscopy image processing. Many software packages expect specific file formats, which means that you WILL have to be converting your data between different file types. 

Scroll down to see an extensive list of possible conversions that you will encounter. Click each link to learn how to convert the file type:

### General notes

**SPIDER:**
* SPIDER files _.spi_ can be individual **2D images, 2D stacks, or 3D volumes**

**IMAGIC**
* IMAGIC files are individual **2D images or 2D stacks**.
* IMAGIC files have BOTH _.img_ and _.hed_ files that share the same name base name. For instance, a stack would have two files associated with it: stack.img and stack.hed. The _.hed_ file contains the image parameters, while the _.img_ file contains the actual images.

**MRC**
* MRC images _.mrc_ (and _.mrcs_) can be **2D images, 2D stacks (_.mrcs_), or 3D volumes**.
* Relion uses _.mrc_ images for all file types: 2D images, stacks, and 3D volumes. Note that Relion uses an extension _.mrcs_ to indicate a stack of _.mrc_ images.

**Relion**
* Since Relion using _.mrc_ images, you simply follow the conventions for converting into/outof MRC format.

**XMIPP**
* XMIPP reads the same images as SPIDER, except it **does NOT read particle stacks**. For particle stacks, you must create a folder containing all individual images that would be within a single stack.

### Imagic conversions 

[Imagic (.img/.hed)  --> SPIDER (.spi)] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#imagic-stack-imghed-to-spider-stack-spi)

[Imagic (.img/.hed)  --> Xmipp/Relion] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#imagicspider-stack-to-xmipprelion) 

[Imagic (.img/.hed)  --> EMAN2/Sparx (.hdf)] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#imagicspider-to-eman2sparx-hdf)

[Imagic (.img/.hed)  --> FREALIGN] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#conversions-to-frealign) 

### SPIDER conversions

[SPIDER (.spi)       --> Imagic (.img/.hed)] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#spider-spi-stack-to-imagic-stack-imghed)

[SPIDER (.spi)       --> Xmipp/Relion] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#imagicspider-stack-to-xmipprelion)

[SPIDER (.spi)       --> EMAN2/Sparx (.hdf)] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#imagicspider-to-eman2sparx-hdf)

[SPIDER (.spi)       --> FREALIGN] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#conversions-to-frealign)

### Relion/Xmipp conversions

[Relion/Xmipp        --> SPIDER (.spi)] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#xmipprelion-to-spider) 

[Relion/Xmipp        --> SPIDER (.spi)](https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#xmipprelion-to-spider) --> [Imagic (.img/.hed)] (https://github.com/temproconsulting/General-use/wiki/Converting-between-file-types#spider-spi-stack-to-imagic-stack-imghed)

[Relion/Xmipp        --> SPIDER (.spi)](https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#xmipprelion-to-spider) --> [EMAN2/Sparx (.hdf)] (https://github.com/temproconsulting/General-use/wiki/Converting-between-file-types#imagicspider-to-eman2sparx-hdf)

[Relion/Xmipp        -->  FREALIGN] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#conversions-to-frealign)

### Gatan format to .mrc

[.dm3 --> .mrc] (https://github.com/temproconsulting/EM-processing/wiki/Converting-between-file-types#dm3-to-mrc)


***

***


### Imagic stack (.img/hed) to SPIDER stack (.spi)

<pre>$ proc2d [stack].img [stack].spi spiderswap</pre>

### Imagic/SPIDER stack to Xmipp/Relion

<pre>$ ./Convert_stack_to_xmippRelion_format.py
usage: Convert_stack_to_xmippRelion_format.py -i <stack.img> -o <output folder name> --num=[number of particles in stack]

options:
  -h, --help  show this help message and exit
  -i FILE     Particle stack in .img or .spi format
  -o FILE     Output folder name for single particles
  --num=INT   Number of particles in stack
  -d          debug</pre>

### Imagic/SPIDER to EMAN2/Sparx (.hdf)

<pre>$ ./Convert_imagicSpider_to_hdf.py -h
Usage: Convert_imagicSpider_to_hdf.py raw_images apix <CTFparfile>

Options:
  --version   show program's version number and exit
  -h, --help  show this help message and exit</pre>

### SPIDER (.spi) stack to Imagic stack (.img/hed)

<pre>$ proc2d [stack].spi [stack].img</pre>

### Xmipp/Relion to SPIDER

<pre>$ ./Convert_xmippRelionParticles_to_stack.py 
usage: Convert_xmippRelionParticles_to_stack.py -i <folder> -o <output stack> --num=[num. of particles] --name=<particle basename>

options:
  -h, --help  show this help message and exit
  -i FILE     Folder containing the particles for analysis
  -o FILE     Particle stack output name in .spi format
  --num=INT   Number of particles in stack
  --name=STR  Particle basename (e.g. data)
  -d          debug</pre>

### .dm3 to .mrc

Converting a Gatan formatted image (.dm3) to mrc:

<pre>$ proc2d [micro].dm3 [micro].mrc mrc</pre>

### Conversions to FREALIGN

This is a bit more complicated, please read more under the [Frealign Refinement] site.