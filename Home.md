# **Welcome to the LukeHand wiki!**

## **1. Setting up your PC and installing dependencies**  
i. Install Visual studio from [here](https://www.visualstudio.com/vs/community/)  
ii. Download the Myo connect app [here](https://www.myo.com/start) and follow the prompts to setup the Myo armband.  
iii. Download the the Armadillo linear algebra library (Version 7.800.2) from [here](http://arma.sourceforge.net/download.html) and save it to a convenient location. Extract the tar file and keep track of this location for step 2.  
iv. Download Open CV (Version 2.4.9) from [here](http://opencv.org/releases.html). Extract and save to a convenient location.     

## **2. Setting up environment variables**
i. Open command prompt as administrator and create a system environment variable for the location of the Open CV libraries by typing the following command:  
     setx -m OPENCV_DIR="Path\To\Your\OpenCV\Directory"   
where Path\To\Your\OpenCV\Directory is the absolute path of the location of your extracted OpenCV directory. For example, if you saved in your Documents folder, the command will be:  
    setx -m OPENCV_DIR="C:\Users\Username\Documents\opencv"   
ii. Create an environment variable for the Armadillo directory you extracted in step 1.iii and set it to ARMADILLO_ROOT    
i.e setx -m ARMADILLO_ROOT="Path\To\Your\Armadillo\Folder"        
iv. Add the OpenCV dll's to your system path by right clicking your windows icon,    
 then click "System" > "Advanced System Settings" > "Environment Variables".    
Edit the Path variable by adding: %OPENCV_DIR%\bin    


## **3. Including headers and libraries to your Visual Studio Project**
i. In  Visual Studio, got to Project > Properties > Configuration Properties > VC++ Directories and under Library Directories    
add $(OPENCV_DIR)\bin and $(OPENCV_DIR)\lib   
ii. Under C/C++ > General > Additional Include Directories add $(OPENCV_DIR)\..\..\include and $(ARMADILLO_ROOT)/include    
iii.Under Linker > Input > Additional Dependencies, add:           
opencv_calib3d249d.lib    
opencv_contrib249d.lib    
opencv_core249d.lib    
opencv_features2d249d.lib    
opencv_flann249d.lib    
opencv_gpu249d.lib    
opencv_highgui249d.lib    
opencv_imgproc249d.lib    
opencv_legacy249d.lib    
opencv_ml249d.lib    
opencv_nonfree249d.lib    
opencv_objdetect249d.lib    
opencv_ocl249d.lib    
opencv_photo249d.lib    
opencv_stitching249d.lib    
opencv_superres249d.lib    
opencv_ts249d.lib    
opencv_video249d.lib    
opencv_videostab249d.lib    

 

