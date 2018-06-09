[[Home]] > [[Using Relion for data processing]] 

## Workflow for analyzing EM data in Relion

> Relion is a power program that can provide users with particle picking, CTF estimation, and analysis tools. 

In order to use Relion, you must make sure that you set up your directories in a way that Relion expects. Namely, that your current working directory has the following directories: 

<pre>$ ls
Class2D       Micrographs       Refine3D
Class3D       Particles
</pre>

Therefore, as the first step in processing, make sure to **copy all of your micrograph** files into the _Micrographs_ folder. 

### Relion workflow 

1. Copy all of your micrograph files into the _Micrographs_ folder. 
1. Picking particles for Relion
 * All methods outlined in the [[particle picking section|https://github.com/temproconsulting/EM-processing-master/wiki/Manual-particle-picking]] are compatible with Relion. The output _.box_ file needs to be named the same name as the micrograph with the exception that it has a _.box_ extension.
1. [[Estimating the CTF|https://github.com/temproconsulting/EM-processing-master/wiki/Estimating-the-CTF#output-relion-compatible-ctf-info-files]]
1. [[Extracting particles|Extracting particles using Relion]]
1. 2D classification:
 * [[To remove junk|https://github.com/temproconsulting/EM-processing-master/wiki/2D-classification#2d-classification-to-remove-junk]]
 * [[For 2D class averages|https://github.com/temproconsulting/EM-processing-master/wiki/Relion-2D-classification-%28Maximum-likelihood%29]]
1. [[3D classification | Relion 3D classification]]
1. [[3D refinement | Relion 3D refinement]]
1. [[Post-processing | Relion post processing]]



