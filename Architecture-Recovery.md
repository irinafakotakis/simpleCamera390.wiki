This page contains the architecture recovered from the Simple-Camera app. The following diagrams were directly extracted from the Kotlin sub-directory of the project. 

###  Class Diagram 
The class diagram has been partitioned into packages. Given that the bulk of the features of the existing application resides in the **activities** and **views** packages, it was necessary for them to have their respective diagrams. The remaining packages have their classes expanded.   
  
<a href="https://imgur.com/y8CJzu1"><img src="https://i.imgur.com/y8CJzu1.png" title="source: imgur.com" /></a>

### Activities Package (updated in Sprint 6)
The expanded classes consists of the **MainActivity**, **SplashActivity**, **SettingsActivity** and **SimpleActivity**. They were all implemented by the Simple-Camera developer(s). All other classes are base classes and extensions imported from the many android libraries and their own shared library [Simple-Mobile-Tools-Commons](https://github.com/SimpleMobileTools/Simple-Commons). 
 
<a href="https://imgur.com/rICzRPc"><img src="https://i.imgur.com/rICzRPc.png" title="source: imgur.com" /></a>

### Views Package (updated in sprint 6)
The expanded classes consists of the **CameraPreview**, **AutoFitTextureView** and **FocusCircleView**. Notice that the **CameraPreview** class contains the core features of the Simple-Camera application including the _captureStillPicture_ and _startRecording_ functions.   

<a href="https://imgur.com/ZeMCDsB"><img src="https://i.imgur.com/ZeMCDsB.png" title="source: imgur.com" /></a>

# Release 1
## Sprint 1 & 2
After the implementation of the basic feature: change docker color. 

### Helpers Package - complete expansion (Sprint 2)
A new class was introduced to the project. The MyPreference class (in pink) in the helper package allows us to save the user's preferred docker color and call the saved data from the main activity page.  
<a href="https://imgur.com/tAwST1w"><img src="https://i.imgur.com/tAwST1w.png" title="source: imgur.com" /></a>

### DockerColorChange Sequence Diagram (Sprint 2)
Because the functionality of the docker color change is embedded in other functions within the MainActivity and SettingsActivity classes, they will not be reflected in the class diagrams. To bypass this problem, a sequence diagram has been made to illustrate the docker color change implementation.
<a href="https://imgur.com/SeHwE9C"><img src="https://i.imgur.com/SeHwE9C.png" title="source: imgur.com" /></a>


# Release Two 
## Sprint 3 & 4
### Changes to the MainActivity class (Sprint 3 & 4)
The class on the left shows the addition of methods for the functionality of the Gridlines and Notification features of Sprint 3. The class on the right contains the new functions for the _Filter Suite_ epic feature, namely the addition of the black & white filter and the saturation filter of Sprint 4. 
                                                                
<pre>                 SPRINT 3                                  SPRINT 4</pre>
<a href="https://imgur.com/mMSY5oh"><img src="https://i.imgur.com/mMSY5oh.png" title="source: imgur.com" /></a>
### Changes to the MyPreview interface (Sprint 4)
Function setCameraEffect() is overridden in the CameraPreview class for Sprint 4. 

<a href="https://imgur.com/VNUpyf8"><img src="https://i.imgur.com/VNUpyf8.jpg" title="source: imgur.com" /></a> 
### Changes to the CameraPreview class (Sprint 4)
The attributes and functions implemented for the black & white filter and the saturation filter of Sprint 4 are highlighted.

<a href="https://imgur.com/76I3V22"><img src="https://i.imgur.com/76I3V22.jpg" title="source: imgur.com" /></a>

# Release Three
### Main Activity

The **MainActivity.kt** class contains the new functions related to selfie-flash, burst-shot, filters, stickers, and timestamps. We also added getters, setters and refactored some functions by adding parameters to facilitate mocking during testing.
 
<a href="https://imgur.com/zcTJBis"><img src="https://i.imgur.com/zcTJBis.png" title="source: imgur.com" /></a>

### MyPreview Interface

One method was added to the interface and overridden in the Camera Preview class.  

<a href="https://imgur.com/vGs9C93"><img src="https://i.imgur.com/vGs9C93.png" title="source: imgur.com" /></a>

### Camera Preview

Overridden isUsingFrontCamera from MyPreview interface.

<a href="https://imgur.com/NOc5WZD"><img src="https://i.imgur.com/NOc5WZD.png" title="source: imgur.com" /></a>