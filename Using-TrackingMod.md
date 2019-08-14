## Step to compile the code

1) Unzip the code. It will create a directory **TrackingMod**

2) Go inside **TrackingMod**, and create a **build** directory inside **TrackingMod**.

3) Go inside **build** directory and run following **cmake** command to build the code using uniform random distribution.    
`   cmake ../ -DGEANT4=ON -DEVE=ON -DSTORE=ON -DUSE_RND=ON `  
  
    **OR** to use CRY ported with code use the following command  
`   cmake ../ -DGEANT4=ON -DEVE=ON -DSTORE=ON -DCRY=ON -DTWO_SIGMA_THRESHOLD=ON`  

    **OR** if you had already installed CRY then use following command  
`   cmake ../ -DGEANT4=ON -DEVE=ON -DSTORE=ON -DCRY=ON -DCRY_BUILT_IN=OFF -DTWO_SIGMA_THRESHOLD=ON`  

    By default the analysis will PAR. If one want TPR analysis then  
    `-DTPR_ANALYSIS=ON`  
    needs to be switched ON.   
   _**At a time either only PAR or only TPR analysis can be done.**_  

    **(OPTIONAL)**  
    To enable filteration based on **UnscatteredTracks** switch ON the following flag when giving cmake command   
   `-DUSE_UNSCATTERED_TRACKS=ON`  
    To enable Threshold selection based on **Two Sigma** switch ON the following flag   
    `-DTWO_SIGMA_THRESHOLD=ON`  
    Once this flag is ON, automatic thresholding based on Two Sigma interval will be applied, so no need to manually  set the threshold value from 1D histogram. 

***  
  **(Specific to tempML branch)**   
  The above flags generates reconstruction events, ie. events detected by all the detectors.  
  A cmake flag **USE_TRIGGER** is added that allows to generate triggering events ie. those events which are detected by Top and Bottom scintillator plane. This will take simulation closer to experimental setup, and allow to do the acceptance study of the setup. To use triggering events use **-DUSE_TRIGGER=ON** in cmake command.  
***

4) Once the above command succeed without error then run following command to compile  
   **if using CRY then**   
       ` make -j4 mainNew Reconstruct GeneratorStats DeviationFromFittedPt TestFit OfflineRunEventHelper testDistribution PlotAngularDeviation`     
   
  
     [**NOTE :** To see the muon angular distribution you have to provided the file name and number of events (which by default set to 1000)  
      _**./testDistribution setup.file 10000**_ ]  
  

   **else**    
       ` make -j4 mainNew ProcessDataFile Reconstruct GeneratorStats DeviationFromFittedPt TestFit OfflineRunEventHelper TestROC PlotAngularDeviation`     
   
  
5) Configuration file :  the default configuration file name is **testMapping.txt** ,
   whatever modification you wanted to do, needs to be done here only.  
   **You can control following things from here**   
   (a) Gun Position in Z direction : Specify position in millimeters (mm) only  
   (b) Number of Events (should be less than 1e7)  
   (c) Details of Top and Bottom Scintillator Planes used for triggering by taking the two fold coincidence.  
   (d) Details of various RPCs in the hodoscope.  
   [Warning : Do not Change the structure of this file, because **DetectorMapping** understands only this 
              structure.  
   NOTE :  Make Sure that there are **NO OVERLAPS**,otherwise the simulation will be unpredictive and it may go to infinite loop]  
6) To run the simulation, run **mainNew** executable by providing macro file as command line argument    
   if compiled with CRY then use  
   `./mainNew cry.mac`  
   else for uniform random angular distribution use following  
   `./mainNew testNew.mac`  
   (by using **testNew.mac** Geant4 will do the simulation using uniform random distribution for muon direction
    and will fire **monoenergetic muons of 1 Gev**. This value can be change by editing the **testNew.mac** file.  
   By using **cry.mac**, Geant4 will take muon's angular and energy distribution from **CRY**)  
7) Output : The Simulation code will produce various type of ouput file as below  
   **(a) DataFile : 1234.root** , this file corresponds to actual data file produced by experiment.  
   **(b) Hits.txt** : This file contains the exact hit points from simulations, and each row is having 3 columns 
                  corresponds to X, Y and Z of 3D hit point in each detector plane  
   **(c) ActualHitAndPixelCenter.txt** : In addition to hit points as mentioned in above file, it also contains 
                                         the center point of Pixel where the muon has pass through. So it has 6 
                                         columns, first 3 columns corresponds to X, Y and Z of exact hit point 
                                         and last three columns corresponds to X, Y and Z of center of Pixel.  
   **(d) ActualAndFittedHits.txt** : In addition to hit points as mentioned in Hits.txt, it also contains 
                                         the fitted hit point. So it also has 6  columns, first 3 columns 
                                         corresponds to X, Y and Z of exact hit point 
                                         and last three columns corresponds to X, Y and Z of point of intersection of fitted line with detector planes. But this needs to be crossed checked by doing the same stuff using the data from **ActualHitAndPixelCenter.txt**  
   **(e) PocaFromExactHit.txt** : This file basically contain the **Point of Closest approach (PoCA)** calculated using incoming and outgoing tracks, and will give first level of reconstruction. This contains four columns,
the first columns are X, Y and Z of **PoCA**, and the fourth columns represent the **scattering** for the particular event  
   **(f) PocaFromFittedHit.txt** : Its same as above file, but the PoCA is calculated using the fitted hit points. So the effect of fitting and exact hits may be clearly seen by plotting the point from _**PocaFromExactHit.txt**_ and _**PocaFromFittedHit.txt**_ in some 3D plotting using.(see point number 8 below)  
     **(g) StatsFromEventAction.txt** : This file contains 7 columns, column 1-3 contains incomingAngle, outgoingAngle, and their difference (outgoingAngle - incomingAngle), column 4-6 contains fittedIncomingAngle, fittedOutgoingAngle and their difference (fittedOutgoingAngle - fittedIncomingAngle), column 7 contains the muon energy. This file will be used by _**GeneratorStats.cpp (PlotDistribution.sh)**_ to show the plots.  

**8) Visualization** : The visualization can be done by using the **PlotPoca.sh** script and specifying the file that one want to visualize. Example as below  
`. PlotPoca.sh PocaFromExactHit.txt`  
This command will plot the full geometry setup along with the calculated PoCA points.

**9) Plots** : To see some interesting plots _(which make sense only with CRY enabled)_ run following command  
     `. PlotDistribution.sh`

**10)** To generate some more output file like **filteredPocaPoint** and **filteredVoxel** use the following command  
    `./OfflineRunEventHelper Exact`

***

To use the real cosmic muon energy and angular distribution, one needs to use either **CRY** or **CORSIKA** library.
   Currently the code is configured to use **CRY**, and can be compiled and linked with **CRY** library by switching **-DCRY=ON** with cmake  
   
   




>   [NOTE : DO NOT edit testNew.mac and cry.mac manually]