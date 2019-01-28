This page contains the architecture recovered from the Simple-Camera app. The following diagrams were directly extracted from the Kotlin sub-directory of the project. 

# Release One 
## Sprint 1
###  Class Diagram
The class diagram has been partitioned into packages. Given that the bulk of the features of the existing application resides in the **activities** and **views** packages, it was necessary for them to have their respective diagrams. The remaining packages have their classes expanded.   
  
<a href="https://imgur.com/wClHFwy"><img src="https://i.imgur.com/wClHFwy.png" title="source: imgur.com" /></a>

### Activities Package - base classes and extensions not expanded
The expanded classes consists of the **MainActivity**, **SplashActivity**, **SettingsActivity** and **SimpleActivity**. They were all implemented by the Simple-Camera developer(s). All other classes are base classes and extensions imported from the many android libraries and their own shared library [Simple-Mobile-Tools-Commons](https://github.com/SimpleMobileTools/Simple-Commons).  

<img src="https://www.pastepic.xyz/images/2019/01/22/Activities_Package54c8e8ce546e3d39.png" alt="Activities_Package54c8e8ce546e3d39.png" border="0">

### Views Package - base classes and extensions not expanded
The expanded classes consists of the **CameraPreview**, **AutoFitTextureView** and **FocusCircleView**. Notice that the **CameraPreview** class contains the core features of the Simple-Camera application including the _captureStillPicture_ and _startRecording_ functions.   

<img src="https://www.pastepic.xyz/images/2019/01/22/Views_Package04745230d5de2ec7.png" alt="Views_Package04745230d5de2ec7.png" border="0">

### Activities Package - complete expansion
<a href="https://imgur.com/huRT1S4"><img src="https://i.imgur.com/huRT1S4.png" title="source: imgur.com" /></a>

### Views Package - complete expansion
<a href="https://imgur.com/YXxmZyo"><img src="https://i.imgur.com/YXxmZyo.png" title="source: imgur.com" /></a>

## Sprint 2
The architecture and diagrams relevant to the implementation of the basic feature will be posted here.