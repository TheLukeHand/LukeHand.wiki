# **Welcome to the LukeHand wiki!**

## **1. Setting up your PC and installing dependencies**  
i. Install Visual studio from [here](https://www.visualstudio.com/vs/community/)  
ii. Download the Myo connect app [here](https://www.myo.com/start) and follow the prompts to setup the Myo armband.  
iii. Download the the Armadillo linear algebra library (Version 7.800.2) from [here](http://arma.sourceforge.net/download.html) and save it to a convenient location. Extract the tar file and keep track of this location for step 2.  
iv. Download Open CV (Version 3.2) from [here](http://opencv.org/releases.html). Extract and save to a convenient location.     

## **2. Setting up environment variables**
i. Open command prompt as administrator and create a system environment variable for the location of the Open CV libraries by typing the following command:  
     setx -m OPENCV_DIR="Path\To\Your\OpenCV\Directory"   
where Path\To\Your\OpenCV\Directory is the absolute path of the location of your extracted OpenCV directory. For example, if you saved in your Documents folder, the command will be:  
    setx -m OPENCV_DIR="C:\Users\Username\Documents\opencv"   
ii. Create an environment variable for the Armadillo directory you extracted in step 1.iii  

## **3. Including headers and libraries to your Visual Studio Project**
