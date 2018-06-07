[[Home]] > [[3D classification & refinement]] > [[Relion 3D classification]]

##Relion 3D classification

The premise of 3D classification is to use an initial starting model to **sort** your particles into 3 or more groups. By using the 3D model, Relion uses maximum likelihood methods to create homogenous classes of  particles that will belong to a given group. 

> 3D classification in Relion computationally 'purifies' your dataset, allowing you to further analyze a homogenous class

This procedure can run on CTF-uncorrected or CTF-corrected data. Commonly, negative stain data will not be CTF corrected, but cryo-EM data will be CTF-corrected.

The following steps outline the options needed to input into the Relion GUI.

1. [[Inputs for 3D classification in Relion|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification#inputs-for-3d-classification-in-relion]]
1. [[Launching & using Relion's GUI | https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification#launching--using-relions-gui]]
1. [[Submitting job to cluster|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification#submitting-job-to-cluster]]
1. [[Example cluster submission script|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification#example-cluster-submission-script]]
1. [[Outputs|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-3D-classification#outputs]]
1. [[Continuing stopped Relion run | Continuing Relion job]] 

####Inputs for 3D classification in Relion

[[After extracting your particles in Relion|Extracting particles using Relion]], you will have all the inputs necessary to run 3D classification. This includes: 
* _.star_ file generated with per-particle CTF and micrograph information. This is named [rootname].star by the extraction step.
* _.mrcs_ and _.star_ files for each micrograph within the folder _Particles/Micrographs_

####Launching & using Relion's GUI

<pre>$ relion & </pre>

Which will open this window: 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion2d_1.png]]

* Input pixel size for your data. This will need to be adjusted to a new pixel size if you binned your data during extraction
* The diameter selected must extend beyond the protein density that you expect, but if it is too wide, you may include too much information and lead to artifacts during analysis.

Now, click on the **3D classification** tab on the left hand list. You will need to enter the following inputs: 
* _Particle star file_ - this file was output after particle extraction and is the rootname specified during extraction with the .star file extension
* _Output file name_ - by default all outputs will be put into a 'Class3D' folder. You can change the run rootname to something more descriptive other than 'run1' if you want.
* _Number of classes_ - this is an important input. The more classes requested, the longer the 3D classification run will take. A good number is 3 to 5 classes. Usually, a few of the classes will be 'bad' and will not make much sense at the end of classification, whereas 1 or 2 will be real classes that should be more homogenous.

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion3dclass1.png]]

Clicking on the next tab **Reference**, you will provide inputs for the 3D model that you will use as an initial model: 
* _Reference map_ - This must be a 3D model in _.mrc_ format that has the **same box size and pixel size** as your single particle data. 
* _Greyscale?_ - Since Relion uses image statistics during image analysis, the algorithms expect that the data conform to specific conventions for their average and standard deviation values. If this initial model did NOT come from Relion, then answer 'No' since the map is not on 'absolute greyscale.'
* _Initial low-pass filter_ -  For 3D classification and refinement, it is important to input a **filtered 3D model in order to avoid model bias.** This means that you can 1) filter your model outside of Relion or 2) you could filter it using Relion as specified here. You should filter your model to 50 - 60 Angstroms to prevent model bias.
* _Symmetry_ - Input symmetry for your molecule. Asymmetric single particles are 'C1'. 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion3d_2.png]]

Clicking on to the next tab **CTF**, Relion asks if you will be performing CTF correction: 
* _CTF - correction?_ - You can only perform CTF correction if you extracted particles using Relion with CTFFIND3 input log files. CTF-correction is recommended for cryo-EM data, and is not necessary for negative stain data.
* _Has reference been CTF corrected?_ - If the 3D model came from Relion as a CTF-corrected output model, then you can answer 'Yes' to this question. Otherwise, 'No'. 
* _Have data been phase-flipped?_ - If you are analyzing negative stain data without CTF-correction, you can input phase flipped particles here and answer 'Yes' to this question. Normally, the answer is 'No'. 
* _Ignore CTFs until first peak?_ - In case the CTF confidence is low for only low-resolution information, then you could set this to 'Yes'. Generally, this is not a problem and we have not seen anyone need to use this option.

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion3d_3.png]]

Clicking through to the **Optimisation** tab, you will input options for the 3D classification run: 
* _Number of iterations_ - provide the total number of iterations over which to run 3D classification. Typical numbers are 25 - 30 iterations. 
* _Regularisation parameter_ - The weighting of the data statistics compared to the 3D model is used during analysis to determine if particles belong to a given group. Therefore, users can change the weighting of the data relative to the model. To more heavily weight the data, select a value of 4 for 3D classification, whereas 3 can be used to weight the data and model more equally. 
* _Mask particles with zeros?_ - This will mask the particle data outside of the given radius to a value of 0. This will help to prevent overalignment of particles to background noise.
* _Reference mask_ - The reference mask is a shape with the value of '1' on the inside of the mask and '0' on the outside of the mask. This is very similar to 'solvent flattening' in X-ray crystallography. If you know the shape of your sample very well, then you can exclude all data that falls outside of a given mask. 
* _Limit resolution E-step to (A)_ - If you think noise is overaligning your data, then limiting the resolution considered during analysis can help to prevent high resolution noise from affecting your analysis. Since 3D classification will not go past 11 or 12 Angstroms, you can limit high frequencies by specifying a limit to 12 Angstroms if you are having trouble classifying your data. 

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion3d_4.png]]

The last tab is the **Sampling** tab, where you input image alignment information. 
* _Perform image alignment?_ - Set this to 'Yes' as you are trying to align and classify your data. If your data were already aligned, you could simply perform classification without alignment by choosing 'No'.
* _Angular sampling interval_ - This value specifies how many different 3D orientations will be searched during 3D classification. The smaller the angular sampling, the more views will be searched. Inherently, small angular samples assumes that your data are high-resolution. 7.5 degrees is a good angular sampling interval for many different sample types.
* _Offset search range_ - This value specifies a radius over which the model will search for the center of the particles selected. In principle, if all particles were centered perfectly, then there would be no need for a search range. But, inevitably particles are off-center by a few pixels and this will correct for this. 
* _Offset search step_ - While searching through the search range, Relion will incrementally search at defined distances away from the center of the image. This increment is defined here as the 'step' of the searching.
* _Perform local angular searches?_ - After performing an initial alignment, you can perform 3D classification within defined angular ranges, thus confining the search to a smaller range, allowing the algorithm to classify more accurately conformational differences in your data.

[[https://github.com/temproconsulting/EM-processing-master/blob/master/wiki/relion3d_5.png]]

At this point, you can can click 'Just show command' and it will output a command that looks like: 

<pre> *** The command is:
`which relion_refine_mpi` --o Class3D/run1 --i particles.star --particle_diameter 200 --angpix 1.77 --ref initial_model.mrc --firstiter_cc --ini_high 60 --ctf --iter 25 --tau2_fudge 4 --K 4 --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --offset_range 5 --offset_step 2 --sym C1 --norm --scale  --j 1 --memory_per_thread 4 </pre>

Take this command and incorporate into a text file that you can use to submit to cluster (e.g. *relion3d_submit.run*). 

####Submitting job to cluster

Depending on your specific cluster setup, these details will change. But, generally, you will need to place this Relion command into a shell script that can be submitted to your cluster (or the cloud) so that it can run over 100+ CPUs.

Most clusters will use a job submission script like Sun Grid Engine (Oracle), where you can submit a text file using the 'qsub' command:

$ qsub relion3d_submit.run

And then you can monitor the outputs into the folder Class3D.

####Example cluster submission script

Here is an example of a cluster submission script:

<pre>#!/bin/csh

#Wall time in seconds
#$ -l h_rt=3600,m_mem_free=4g 

#Name of job
#$ -N submitrelion3d

#Use current working directory
#$ -cwd 

#Use verbose output
#$ -V

#Number of CPUs
#$ -N 120

#Submission command

mpirun -np $NSLOT relion_refine_mpi --o Class3D/run1 --i particles.star --particle_diameter 200 --angpix 1.77 --ref initial_model.mrc --firstiter_cc --ini_high 60 --ctf --iter 25 --tau2_fudge 4 --K 4 --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --offset_range 5 --offset_step 2 --sym C1 --norm --scale  --j 1 --memory_per_thread 4</pre>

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

For each iteration that it completes, there will be five files. For example, iteration 8 for run1: 
* run1_iter008_class00?.mrc - 3D volumes for each class, numbered from one to the number of classes requested.
* run1_iter008_class00?_angdist.bild - A file that shows a 3D histogram of each euler angle direction used for the 3D model. Open in UCSF Chimera along with the 3D model to make sure that there are not any overrepresented classes used in the 3D reconstruction. 
* run1_iter008_data.star - text file with per-particle CTF/score information
* run1_iter008_model.star - STAR file that should be [[opened in Relion to view 3D models|https://github.com/temproconsulting/EM-processing-master/wiki/Opening-particle-stacks-and-images#relion]]
* run1_iter008_optimiser.star - STAR file with 3D classification information 
* run1_iter008_sampling.star - STAR file with 3D classification information 