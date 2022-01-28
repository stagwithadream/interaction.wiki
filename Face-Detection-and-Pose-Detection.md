RNCamera library of the React Native is a wrapper that brings the power of Google MLKit to the React Native apps. 
ML Kit's face detection API, can detect faces in an image, identify key facial features, and get the contours of detected faces. 

Key features of ML Kit Face Detection:

Real-time Face detection

Face contours
 
Facial expression recognition: whether a person is smiling or has their eyes closed.

The face detection tool of the Google ML Kit has been built using the BlazeFace algorithm, and the blaze face model was developed on top of the SSD base model. Several 20 enhancements have been made to the architecture of the base model in order to reduce the detection time. Increased kernel size and usage of a particular unit called ‘Blaze block’ was few of those. Also, this model has specifically been designed to utilise the power of mobile GPU. Moreover, as per the literature, the model has been highly encouraged by the community to use for real-time face detection. Due to these reasons, Google ML Kit was selected for face detection in the application. 

Google ML Kit face detector was used in this application as this class can be customised according to the user needs by a variety of configurations provided. “Fast mode” is set in this configuration to achieve higher performance in real-time video, if the CPU resources are low. 

Detection times are comparatively very low when using Google ML Kit.

The ML Kit method took around 60 to 70 milliseconds[link to the comparative analysis paper], while the Caffe method recorded 230 to 235 milliseconds to process a frame.

**Thresholds of landmarks from Observations:**

Nose: 80

Eye: 75

Shoulder: 40

Elbow: 40

Wrist: 50




