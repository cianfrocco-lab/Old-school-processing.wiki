[[Home]] > [[IT Administrators]]

### Compatible linux operating systems

All major distributions of linux are compatible with EM processing:

* CentOS 5+
* Ubuntu 12+
* Red Hat 6+
* Scientific Linux 6+

NOTE: Many software packages below assume 64-bit OS

### Software required on individual workstations

* [[Relion (v1.3 or v1.4)|http://www2.mrc-lmb.cam.ac.uk/relion/index.php/Download_%26_install]]
* [[EMAN (v1.9)|http://blake.bcm.edu/emanwiki/EMAN1]]
* [[EMAN2 (v2.1+)|http://blake.bcm.edu/emanwiki/EMAN2]]
* [[XMIPP (v2.4)|http://xmipp.cnb.csic.es/twiki/bin/view/Xmipp/NewDownload]]
* [[SPIDER (v22.03) |http://spider.wadsworth.org/spider_doc/spider/docs/spider.html]] 
* [[SPIDER (v13.00) | http://spider.wadsworth.org/spider_doc/spider/download/spiderweb.13.00.tar.gz.27oct05]]
* [[TiltPicker (import-patched)|https://github.com/leschzinerlab/Tiltpicker_import_patched]]
* [[Chimera (v1.10.2+)|https://www.cgl.ucsf.edu/chimera/download.html]]
* [[git|https://git-scm.com/]]
* [[ResMap |http://resmap.sourceforge.net/]] 

All of these packages are offered through the [[SBGrid consortium|https://sbgrid.org/]]. 

All software packages should be loaded simultanesouly into the user _$PATH_ and _$PYTHONPATH_. 

### Software dependencies 

* numpy: http://numpy.scipy.org
* scipy: http://scipy.org
* wxPython: http://www.wxpython.org
* python imaging library (PIL): http://www.pythonware.com/products/pil

### Software paths expected to be in users $PATH & $PYTHONPATH:

* 'spider' and 'spidermp': Spider bin directories
* 'chimera': UCSF Chimera
* 'ApTiltPicker_import.py': ApTiltPicker_import.py
 * Requires python path to be set according to doc 'ApTiltPicker/docs/INSTALL.txt' 

### Software required on computing clusters
 
* [[Relion (v1.3 or v1.4)|http://www2.mrc-lmb.cam.ac.uk/relion/index.php/Download_%26_install]]
