[[Home]] > [[3D classification & refinement]] > [[Relion 3D refinement]]

##Relion 3D refinement

Now that you have performed [[3D classification|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification]], you will select a single class (or multiple classes) that are considered to be 'homogenous' and will refine them further in an exhaustive manner. This will help you to achieve a higher resolution structure than that previously generated during 3D classification. 

> 3D refinement in Relion pushes your data to its limit, helping to get to the highest resolution possible.

This procedure can run on CTF-uncorrected or CTF-corrected data. Commonly, negative stain data will not be CTF corrected, but cryo-EM data will be CTF-corrected.

The following steps outline the options needed to input into the Relion GUI.

1. [[Inputs for 3D refinement in Relion|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#inputs-for-3d-refinement-in-relion]]
1. [[Selecting particles that belong to a specific class after 3D classification |https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#selecting-particles-that-belong-to-a-specific-class-after-3d-classification]]
1. [[Launching & using Relion's GUI | https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#launching--using-relions-gui]]
1. [[Submitting job to cluster|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#submitting-job-to-cluster]]
1. [[Example cluster submission script|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#example-cluster-submission-script]]
1. [[Outputs|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-refinement#outputs]]
1. [[Continuing stopped Relion run | Continuing Relion job]] 

####Inputs for 3D refinement in Relion

You will need a _.star_ file for the input particles that will be refined. This can be the original _.star_ file that contains all of your particles or it could be a subset that you have selected because they belong to a homogenous class that resulted from 3D classification (see below). 

* _.star_ file generated with per-particle CTF and micrograph information. This is named [rootname].star by the extraction step.
* _.mrcs_ and _.star_ files for each micrograph within the folder _Particles/Micrographs_

####Selecting particles that belong to a specific class after 3D classification 

You can use Relion's 'Display' feature within the Relion GUI to select particles that below to a certain class after 3D classification finishes. This would be useful if you had only one or two classes after 3D classification that were homogenous and warranted further refinement. 

First, find the *_model.star* file associated with the iteration of 3D classification that you liked the most. For example, the 22nd iteration of this 3D classification looked the best: 

<pre>Class3D/run1_it022_model.star</pre>

Select this file using the [[Relion 'Display' feature|https://github.com/temproconsulting/EM-processing-master/wiki/Opening-particle-stacks-and-images#relion]].

Then, the following window will display a single slice through each volume. Select the class(es) that you like by left clicking with your mouse (you'll see a red box appear about around the classes that you selected). Then, click click one of these selected classes and choose **SAVE star with particles from selected classes**: 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_class_select.png]]

Now,specify an output name for this *.star* file. In order to keep everything straight, naming the selected file the same base name as original file but with a suffix like '_class3.star' is helpful. 
 
####Launching & using Relion's GUI

<pre>$ relion & </pre>

Which will open this window: 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion2d_1.png]]

* Input pixel size for your data. This will need to be adjusted to a new pixel size if you binned your data during extraction
* The diameter selected must extend beyond the protein density that you expect, but if it is too wide, you may include too much information and lead to artifacts during analysis.

Now, click on the **3D auto-refine** tab on the left hand list. You will need to enter the following inputs: 
* _Particle star file_ - This should be the 'selected' star file from above, or the originally extracted particle star file
* _Output rootname_ - The output rootname for this refinement. It will be written into a folder named 'Refine3D'

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_refine1.png]]

Clicking onto the next tab, **Reference**, you will provide inputs for the 3D model that you will use as an initial model: 
* _Reference map_ - This should be a volume from one of the selected classes from 3D classification.
* _Greyscale?_ - If you are using a 3D volume from 3D classification, then the answer to this question is 'Yes'. Otherwise, 'No'.
* _Initial low-pass filter_ -  For 3D classification and refinement, it is important to input a **filtered 3D model in order to avoid model bias.** This means that you can 1) filter your model outside of Relion or 2) you could filter it using Relion as specified here. You should filter your model to 50 - 60 Angstroms to prevent model bias.
* _Symmetry_ - Input symmetry for your molecule. Asymmetric single particles are 'C1'. 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_refine2.png]]

Clicking onto the next tab, **CTF**, you will decide if you are correcting the CTF of your model: 
* _CTF - correction?_ - You can only perform CTF correction if you extracted particles using Relion with CTFFIND3 input log files. CTF-correction is recommended for cryo-EM data, and is not necessary for negative stain data.
* _Has reference been CTF corrected?_ - If the 3D model came from Relion as a CTF-corrected output model, then you can answer 'Yes' to this question. Otherwise, 'No'. 
* _Have data been phase-flipped?_ - If you are analyzing negative stain data without CTF-correction, you can input phase flipped particles here and answer 'Yes' to this question. Normally, the answer is 'No'. 
* _Ignore CTFs until first peak?_ - In case the CTF confidence is low for only low-resolution information, then you could set this to 'Yes'. Generally, this is not a problem and we have not seen anyone need to use this option.

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_refine_4.png]]

Clicking through to the **Optimisation** tab, you will input options for the 3D refinement run:
* _Mask particles with zeros?_ - This will mask the particle data outside of the given radius to a value of 0. This will help to prevent overalignment of particles to background noise.
* _Reference mask_ - The reference mask is a shape with the value of '1' on the inside of the mask and '0' on the outside of the mask. This is very similar to 'solvent flattening' in X-ray crystallography. If you know the shape of your sample very well, then you can exclude all data that falls outside of a given mask. 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_refine_5.png]]

The last tab to use is the **Auto Sampling** tab: 
* _Angular sampling interval_ - Auto-refine will perform auto sampling during refinement, which means that it will use angular steps that are dictated by the given resolution of your 3D model. So, no need for input here.
* _Offset search range_ - This value specifies a radius over which the model will search for the center of the particles selected. In principle, if all particles were centered perfectly, then there would be no need for a search range. But, inevitably particles are off-center by a few pixels and this will correct for this. 
* _Offset search step_ - While searching through the search range, Relion will incrementally search at defined distances away from the center of the image. This increment is defined here as the 'step' of the searching.
* _Local searches from auto-sampling?_ - This default value works for all projects, leave as is.

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion_refine_6.png]]

At this point, you can can click 'Just show command' and it will output a command that looks like: 

<pre> *** The command is:
`which relion_refine_mpi` --o Refine3D/run1 --auto_refine --split_random_halves --i particles_sel.star --particle_diameter 200 --angpix 1 --ref Class3D/run1_iter022_class1.mrc --ini_high 60 --ctf --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --auto_local_healpix_order 4 --offset_range 5 --offset_step 2 --sym C1 --low_resol_join_halves 40 --norm --scale  --j 1 --memory_per_thread 4 </pre>

####Submitting job to cluster

Depending on your specific cluster setup, these details will change. But, generally, you will need to place this Relion command into a shell script that can be submitted to your cluster (or the cloud) so that it can run over 100+ CPUs.

Most clusters will use a job submission script like Sun Grid Engine (Oracle), where you can submit a text file using the 'qsub' command:

 $ qsub relion3d_refine_submit.run

And then you can monitor the outputs into the folder Refine3D.

####Example cluster submission script

Here is an example of a cluster submission script:

<pre>#!/bin/csh

#Wall time in seconds
#$ -l h_rt=3600,m_mem_free=4g 

#Name of job
#$ -N submitrelionrefine3D

#Use current working directory
#$ -cwd 

#Use verbose output
#$ -V

#Number of CPUs
#$ -N 120

#Submission command

mpirun -np $NSLOT relion_refine_mpi --o Refine3D/run1 --auto_refine --split_random_halves --i particles_sel.star --particle_diameter 200 --angpix 1 --ref Class3D/run1_iter022_class1.mrc --ini_high 60 --ctf --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --auto_local_healpix_order 4 --offset_range 5 --offset_step 2 --sym C1 --low_resol_join_halves 40 --norm --scale  --j 1 --memory_per_thread 4</pre>

####Outputs

As Relion runs on your cluster, there will be text output to the standard out files, which includes information that will look like this: 

```
Auto-refine: Angular step= 3.75 degrees; local searches= false
 Auto-refine: Offset search range= 6.5 pixels; offset step= 1.5 pixels
 CurrentResolution= 18.6 Angstroms, which requires orientationSampling of at least 12.8571 degrees for a particle of diameter 160 Angstroms
 Oversampling= 0 NrHiddenVariableSamplingPoints= 479232
 OrientationalSampling= 7.5 NrOrientations= 36864
 TranslationalSampling= 3 NrTranslations= 13
```

For each iteration that it completes, there will be five files. For example, iteration 22 for run1: 
* Refine3D/run1_iter022_half1_class001.mrc - 3D volumes for each half volume, where the half volumes are used for the FSC curve calculation
* Refine3D/run1_iter022_half1_class00?_angdist.bild - A file that shows a 3D histogram of each euler angle direction used for the 3D model. Open in UCSF Chimera along with the 3D model to make sure that there are not any overrepresented classes used in the 3D reconstruction. 
* Refine3D/run1_iter022_half1_class001.mrc - 3D volumes for each half volume, where the half volumes are used for the FSC curve calculation
* Refine3D/run1_iter022_half1_class00?_angdist.bild - A file that shows a 3D histogram of each euler angle direction used for the 3D model. Open in UCSF Chimera along with the 3D model to make sure that there are not any overrepresented classes used in the 3D reconstruction.  
* Refine3D/run1_iter022_data.star - text file with per-particle CTF/score information
* Refine3D/run1_iter022_half?_model.star - STAR file that should be [[opened in Relion to view 3D models|https://github.com/temproconsulting/EM-processing-master/wiki/Opening-particle-stacks-and-images#relion]]
* Refine3D/run1_iter022_optimiser.star - STAR file with 3D classification information 
* Refine3D/run1_iter022_sampling.star - STAR file with 3D classification information 
