**## StartRecording:** This function is called when the user clicks on the record video button. 

This function does the following things:

1. Starts the camera for recording video.
2. Starts a timer of 10 minutes.
3. Saves the recorded video in the camera roll and updates the props of the same. 
4. Captures a picture(View Shot) and sends it to the react-native-face detection(RNFD) function

## **StopRecording:** This function is called when the video record button is pressed while recording.

This function does the following:
1. Stops the camera which was recording.
2. Stops the timer.
3. Updates Props.


## **RNFD**: this accepts the view shots from the startRecording function, processes the pictures for faces and then passes this out to the UI(Which shows the total number of faces in the frame).
