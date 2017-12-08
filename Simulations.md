We need Geant4 simulations  

List of Particles one should know before running Geant, because one has to create particles and geant has provided many way to create particles, out of that one is as follows:  
Create particles using the category to which it belongs, so Geant has categorized the particles in following categories  
1) G4BosonConstructor  
2) G4LeptonConstructor  
3) G4MesonConstructor  
4) G4BarionConstructor  
5) G4IonConstructor  
6) G4ShortLivedConstructor

Now to see which particle belongs to which category one should refer to following wiki link:  
https://en.wikipedia.org/wiki/List_of_particles  

Inorder to create targets and detectors, one has to specify their material, which can be easily specified by using Geant_NIST database. Material using  NIST database for geant can be found at following link:  
http://geant4.web.cern.ch/geant4/workAreaUserDocKA/Backup/Docbook_UsersGuides_beta/ForApplicationDeveloper/html/apas08.html  


Once you are able to create the particle and able to run the program then at the IDLE prompt you can fetch a lot of useful information about your program environment like:  
1) /process/list : this command gives you the names of all registered process in your code  
2) /particle/list : this give you the names of all registered particles in your code.  
3) /process/inactivate : this can be used to DEactivate some process, which we don't need in the simulation.  
4) /process/activate : this can be used to activate it back.  



Below are some of the useful links  
http://www-geant4.kek.jp/g4users/g4tut07/docs/SensitiveDetector.pdf  

Material Related to Physcis of G4  
http://geant4.slac.stanford.edu/SLACTutorial14/Physics1.pdf  
http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/PhysicsReferenceManual/fo/PhysicsReferenceManual.pdf  
http://www-heaf.hepl.hiroshima-u.ac.jp/glast/glastold/glast-hp/Geant4/applDeveloperMerged.pdf  


Tutorials  
https://www-zeuthen.desy.de/geant4/g4course2011/day1/overview.html  

LectureNotes  
http://www.ge.infn.it/geant4/events/nss2003/geant4course.html  

Tutorial for EM Physics  
http://geant4.slac.stanford.edu/JLAB2012/EM_Physics.pdf  

Contains nice table for various Processes and their UserInterface  
http://geant4.web.cern.ch/geant4/collaboration/working_groups/electromagnetic/  

Information about various physics processes  
https://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/ForApplicationDeveloper/html/ch05s02.html  

Good link for specifying materials in Geant4  
http://geant4.in2p3.fr/2007/prog/GiovanniSantin/GSantin_Geant4_Paris07_Materials_v08.pdf  

Not sure but may be useful  
http://www.physics.rutgers.edu/ugrad/389/muon/muonphysics.pdf  

Retrieving information from Geant4  
https://www.ge.infn.it/geant4/training/ornl_2008/retrievinginformationfromkernel.pdf  

https://agenda.infn.it/getFile.py/access?sessionId=14&resId=0&materialId=0&confId=7805

Nice Geant4 link  
http://geant4.in2p3.fr/2005/Workshop/ShortCourse/session1/M.Asai.pdf

Nice Geant4 Tips  
http://geant4.slac.stanford.edu/Tips/

