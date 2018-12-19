## Things to Implements  
1) Its is observed that if we do **uniform random sampling** on the pixel of interest, then after **filtering** we are not getting some interesting results.  
Now the next target would be to do sampling from **Gaussian distribution** with mean at the center of pixel and sigma of may be **half the stripwidth**,  and then see the result. This should be done on **priority basis**, and whatever is the results, they must be commented here. with reconstructed image (if possible)  

2) It will interesting to see the hit point pattern (in X and Y direction) of individual pixel. The set of histograms of all the Pixels should be written to a single ROOT file named Pixel.root .    

3) Integrate **CORSIKA** with the code and compare the results of **CRY** with **CORSIKA**.  

4) [Iterative PoCA](http://home.iitk.ac.in/~shikhap/saurabh.pdf) (Can be done quickly), but needs proper validation  
(Implementation exist in ImageReconstrucion class, needs a very thorough validation)  

5) Making code independent of detector dimension : This allows us to play with detector of different dimension and with the strips of different dimension. So instead of doing hardcoding of detector dimension (wherever used)
get the dimension (detector size and strip size) from object of Detector returned by DetectorMapping. 

6) Study and implementation of the detector Acceptance  

7) [Very nice and useful link](http://www.physics.mcgill.ca/~francois/projects/spark/Reports/201209_blanchard_spark.pdf)  

8) Gaussian Mixture Model can be used to do unsupervised learning and to identify the clusters.  
   https://scikit-learn.org/stable/modules/mixture.html#gaussian-mixture  
   (SOMETHING ALREADY IMPLEMENTED upto a point) but we have to tell the number of Gaussian that we
   want to feed.  





## Study to do
**1) Effect of vertical Gap between the detectors on the reconstruction :** It seems that vertical gap between the detectors plays a very crucial role, and may be having a considerable effect on reconstruction. This study needs to be done.  

**2) Effect of strip size:** It very clear that reducing the strip size will give more appropriate hit location, and thus improved reconstruction. To quantify this, we need to study this using simulation.  
