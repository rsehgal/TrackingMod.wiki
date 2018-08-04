## Step to compile the code

1) Unzip the code. It will create a directory **TrackingMod**
2) Go inside **TrackingMod**, and create a **build** directory inside **TrackingMod**.
3) Go inside **build** directory and run following **cmake** command  
`   cmake ../ -DGEANT4=ON -DEVE=ON -DSTORE=ON -DUSE_RND=ON `
4) Once the above command succeed without error then run following command to compile
   ` make -j4 mainNew ProcessDataFile Reconstruct`  
5) Configuration file :  the default configuration file name is **testMapping.txt** ,
   whatever modification you wanted to do, need to be done here only.
6) To run the simulation, run mainNew executable by providing macro file as command line argument    
   `./mainNew testNew.mac`  



>   [NOTE : DO NOT EDIT testNew.mac and cmd.file manually]