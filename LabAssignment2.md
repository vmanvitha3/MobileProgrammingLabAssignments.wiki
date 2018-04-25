### Mobile/Cloud Programming Lab2 Report

**Source Code:**
<a href="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/tree/master/Lab2/Source">Click here</a>

***

### PART – I:

### StepCounter APP

**Objective:**

The objective is to count the number of steps when the user clicks on the START PEDOMETER button and stops when the user clicks on stop button

**Steps:**

Add the following code to MainActivity.java

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/StepCounter/variables.PNG">


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/StepCounter/Code.PNG">



**Input/output Screenshots:**


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/StepCounter/output2.jpeg">


 
### PART – II:

### FaceTracker APP

**Objective:**

To create an application which recognizes facial features given a picture or video and to display their smile, eyes status.

**Features:**

This application has following features:

* It allows detection of multiple pictures at the same using rear-facing camera
* It does feature prediction after detection
* Finally, it displays the status of their eyes and smile

**Steps:**

1.	We need to add few dependencies as pre-requisites.

2.	First, we need to check if permission has been granted to access camera if it is not granted then we need to grant permission


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step2.PNG">


3.	We create and initialize an object of FaceDetector class by calling createCameraSource() method. This object will fetch photos after starting camera which in turn will be sent to a detector to detect faces


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step3.PNG">


4.	The processor will process the face and for properties like eyes, wink, closed, open and smile etc.,
5.	Each face is assigned a new tracker to track detection throughout the usage of the camera using a face tracker which is created by GraphicFaceTrackerFactory. The face tracker is linked to newly created face.


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step5.PNG">


6.	A new tracker id is created for each face and will be used throughout the video. Whenever there is a change in position or movement in the face, the information on face graphic is updated. Whenever tracker cannot find a face it hides the information related to missing face graphic.

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step6_1.PNG">


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step6_2.PNG">



7.	The FaceGraphics class renders the position of the face, landmarks and orientation associated with graphic overlay view
8.	Draw method calculates coordinates before drawing using canvas.
9.	Happiness is calculated using Face Object’s getIsSmilingProbability() method. Using this we evaluate whether eyes are closed or open, if a person is smiling or frowning. We compare using already set threshold values and derive the output

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step9.PNG">

10.	To detect the direction of where the person is looking we use getPrediction() method. Nine different possibilities occur using EulerY and EulerX parameters from the face.

<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/Step10.PNG">


 **Input/output Screenshots:**
 
<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/img1.jpeg">


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/img3.jpeg">


<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/img6.jpeg">



<img src="https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab2/Documentation/FaceTracker/img11.jpeg">


 
 **Configurations:**

* Android studio with JDK needs to be installed on pc
* Use Mobile Vision API to build this application
* Add Internet permissions to the manifest file

 **Limitations:**

* FaceTracker application is used for videos and also for images. It can track features using only rear-facing camera cannot use front-end camera
* Face recognition is not possible using this API
