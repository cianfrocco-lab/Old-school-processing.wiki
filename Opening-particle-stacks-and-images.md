[[Home]] > [[Image Display| Opening-particle-stacks-and-images]]

## Displaying images, particle stacks, and 3D volumes

When it comes to processing EM data, you will be visually inspecting micrographs, particle stacks, and 3D volumes constantly throughout the analysis workflow. 

### Overview of programs & types of images/volumes that can be displayed 

Below is a list of common software packages that are used for visualizing 2D or 3D data. Keep in mind that each program may have different ways of displaying 2D or 3D data, [[depending on the type of data that you inputting|Converting-between-file-types]]: 

* [[EMAN2|https://github.com/temproconsulting/EM-processing/wiki/Opening-particle-stacks-and-images#eman2]]
* [[EMAN|https://github.com/temproconsulting/EM-processing/wiki/Opening-particle-stacks-and-images#eman]]
* [[Relion|https://github.com/temproconsulting/EM-processing/wiki/Opening-particle-stacks-and-images#relion]]
* [[Chimera|https://github.com/temproconsulting/EM-processing/wiki/Opening-particle-stacks-and-images#chimera]]

#### EMAN2

EMAN2 is used to visualize **2D images/stacks or slices through a 3D model** using the command _e2display.py_: 

<pre>$ e2display.py [input].img</pre>

#### Relion

In addition to providing users with an interface with which to generate commands to run analysis routines, Relion is able to display **2D images/stacks and slices through a 3D volume**.

To open a 2D image/stack or slices through a 3D volume, first open Relion via the command line: 

<pre>$ relion </pre>

This will open Relion's main window. Then click 'Display' in the lower left hand corner: 

[[https://github.com/temproconsulting/EM-processing/blob/master/wiki/relion1.png]]

On the next screen, using the file navigator to locate your 2D image/stack or 3D volume of interest. You may need to select 'All file types' from the 'Show' pull down menu if your files are *.spi* or *.img/hed*:

[[https://github.com/temproconsulting/EM-processing/blob/master/wiki/relion2.png]]

After clicking 'OK', you will be presented with a screen that has display options. These options allow you to magnify/bin the displayed images or change the layout of the images displayed. (Typically, values are left as the default number, but you could decrease the scale if the images have a large box size):

[[https://github.com/temproconsulting/EM-processing/blob/master/wiki/relion3.png]]

The resulting window will always be a series of 2D images. This could be a single image, particle stack, or 3D volume slices. In this example, it is 3D volume slices: 

[[https://github.com/temproconsulting/EM-processing/blob/master/wiki/relion4.png]]
 
#### EMAN

EMAN is used to visualize **2D images/stacks or a 3D model in projection.** 

This is achieved by 1) opening the main 'eman' Graphical User Interface (GUI) or 2) directly opening a stack/3D volume. 

To visualize 2D images/stacks, you can open them directly using 'v2': 

<pre>$ v2 [stack].img</pre>
<pre>$ v2 [image].mrc</pre>

Or by opening them using the EMAN GUI: 

<pre>$ eman</pre>

Will open the window:

![eman](https://cloud.githubusercontent.com/assets/1464469/3524333/a1ff7bbc-0766-11e4-9f9a-18bbf3abbc74.png)

By clicking on *Browse Files/History* you will be taken to a new window: 

![eman2](https://cloud.githubusercontent.com/assets/1464469/3524349/e5bb1ece-0766-11e4-8f0e-2e4a96940584.png)

Clicking on **Matrix View** will open a new window showing the stack of particles. 

Notice that when you click on any image file types, EMAN will try to display the box size and stack size. For instance, in the above example, under **IMAGIC Image** you see **1 of 200 Images** and **72 x 72 pixels** because the corresponding stack is 200 particles with a box size of 72 pixels.

To visualize a **3D model in projection**, simply select a 3D volume from the EMAN GUI. This will show you a 2D projection through the volume that can *rotated* by right clicking on the image and dragging. This will change the projection direction and change the 2D projection concomitantly. 

#### Chimera 

Chimera is used to interactively **visualize 3D volumes**. These volumes can be in _.spi_ or _.mrc_ format, or a variety of other formats. To open Chimera, you can click the icon on your Desktop or simply call the command from the command line: 

<pre>$ chimera </pre>

This will open UCSF Chimera. Within this software package, you can open a 3D volume by going to: 

File > Open > (select 3D volume)

It will then display your volume as an **isosurface**, which means that the 3D information is being interpreted into a single surface at any given threshold: 

[[https://github.com/temproconsulting/EM-processing/blob/master/wiki/maxresdefault.jpg]]