[[Home]] > [[2D classification]] > [[Auto Align | Auto Align (Neural network)]]

## Running *Auto_Align.py*

By wrapping the neural network-based algorithm into a python script, **TEM | pro** offers a single python command that will perform the iterative analysis for you. 

1. [[Preparing the single particles|https://github.com/cianfrocco-lab/Old-school-processing/wiki/Auto-Align-(Neural-network)#preparing-the-single-particles]]
1. [[Running Auto_Align.py|https://github.com/cianfrocco-lab/Old-school-processing/wiki/Auto-Align-(Neural-network)#running-auto_alignpy-1]] 
1. [[Input options for Auto_Align.py|https://github.com/cianfrocco-lab/Old-school-processing/wiki/Auto-Align-(Neural-network)#input-options-for-auto_align]] 
1. [[Outputs|https://github.com/cianfrocco-lab/Old-school-processing/wiki/Auto-Align-(Neural-network)#outputs]]
 
#### Preparing the single particles

In general, it is better to go from a wide number of references (**~10 particles / class**) to (**100-200 particles / class**) over the course of 8 - 9 iterations. This casts a wide-net to start, but since there are ~10 particles / class, there should be some underlying signal that has been enriched. 

To facilitate particle alignment, it helps to perform both low and high pass filters to your particles, in addition to applying a circular mask. 

Example command to prepare your particle stack:
<pre>$ EM-processing/2D-classification/prep_stack_for_2DAlignment.py -i stack_00_sel.img --num=562 --apix=4 --lp=15 --hp=250 --mask=60</pre>
* _stack.img_ - input imagic stack
* _stack_prep.img_ - output imagic stack, filtered and masked
* _apix=4_ - pixel size of images (4 A/ pix in this example)
* _hp=250_ - high pass filter (Angstroms)
* _lp=15_ - low pass filter (Angstroms)
* _mask=60_ - circular mask applied to particles (pixel radius)

#### Running _Auto_Align.py_

To run _Auto_Align.py_, you can see all of the input options by running it without any commands:

<pre>$ EM-processing/2D-classification/Auto_Align.py 
usage: Auto_Align.py -i <stack> -o <output folder for results> --num=[number of particles in stack] --iter=[num. of iterations] --start=[starting class number] --final=[final class number]

options:
  -h, --help    show this help message and exit
  -i FILE       Particle stack (.img)
  -o FILE       Output folder name for iterative alignment & classification
  --num=INT     Number of particles in stack
  --iter=INT    Number of iterations
  --start=INT   Starting number of classes
  --final=INT   Final number of classes
  --imagic      Flag to use Imagic for MRA
  --eman        Flag to use EMAN for MRA
  --spider      Flag to use SPIDER for MRA
  --radius=INT  SPIDER input option: radius for searching (pixels)
  --nomirrors   SPIDER input option: flag to NOT check mirrors  (for RCT)
  --keep        Flag to keep aligned stacks from iterative alignment
  -d            debug</pre>

Considering that this program will be calculating inter-particle scores, the more CPUs on your workstation, the faster the program will run. 

#### Input options for _Auto_Align_

**-i _input stack_** Input stack, imagic stack (.img/hed)

**-o _output folder_** Folder for alignment outputs. The program will create this folder when you submit the command.

**--num=_number of particles_** Number of particles in input stack

**--iter=_number of iterations_** Number of iterations for alignment. Usually 8 - 10 will be sufficient.

**--start=_starting number of classes_** Number of references calculated in first iteration. 

**--final=_final number of classes_** Number of references in final iteration.

**--imagic / --spider / --eman** Specify software for multi-reference alignment.

**--keep** By default, the program will delete all intermediate particle stacks created during the alignment. If you would like to keep them instead of deleting them, specific this input option.

If **_--spider_** is specified, you need to specify the radius you wanted searched:

**--raidus=_radius for searching_** Radius (in pixels) searched during alignment

**--nomirrors** Include this option to NOT check mirrors during alignment. This option is only important during 2D alignment for RCT / OTR volume calculation.

#### Outputs

Into the output folder specified above (e.g. 'first_align'), this program will output a series of folders named in order up until the final number of iterations specified by the user (e.g. 10): 

<pre>first_align/auto_iteration_1
first_align/auto_iteration_2
...
first_align/auto_iteration_10</pre>

Into each auto_iteration folder, there will be the following outputs. 

##### Class averages

These are 2D stacks of class averages calculated for a given iteration. They are named: 

<pre>first_align/auto_iteration_1/classsums1_avg.img/hed
...
first_align/auto_iteration_10/classsums10_avg.img/hed</pre>

##### Particle membership per class

To help you determine which particle went to which class for a given iteration, there are text files numbered according to the class average number, and they contain lists of particle numbers to indicate which particle went into which class: 

<pre>first_align/auto_iteration_1/classsums1_class_0001.spi
...
first_align/auto_iteration_1/classsums1_class_0200.spi</pre>

##### References used for alignment

For each set of class averages, there are also filtered, aligned class averages for each iteration that were used to align all single particles: 

<pre>first_align/auto_iteration_1/classsums1_center.img
first_align/auto_iteration_1/classsums1_center_prep.img
first_align/auto_iteration_1/classsums1_center_prep_mask.img
first_align/auto_iteration_1/classsums1_center_prep_mask_norm.img</pre>

Where the above files are listed accordingly: the original class averages were 1) centered, and then 2) each class average was aligned to all other averages, and then the 3)resulting averages are masked, and 4) normalized.  