# Purpose: 
The goal of using OpenCV is to ultimately identify pogs, what pog it is, and if a pog is flipped or not. This is ultimately for Poke Pucks, for its live games so that it can be streamed. 

# Setup: 
Download or fork all code within the OpenCV folder.
Download node_modules with ‘npm i’.
Run server with ‘node server.js’.

# Operating Instructions: 
The server will be on port 3000, use “http://localhost:3000/” to view the hosted server.
When on the server, you will be asked if you want to allow this page to use your camera. Select the desired camera, then click allow, within a few seconds, the cameras will start to display their feed.
The top left camera is a live feed with no filters.
The top right camera is a filtered feed, that shows the user exactly what is being used in the process of detecting circles; It is updated every half second 
The bottom left camera is a filtered feed, that shows the user the results of detecting circles without any other filters; It is updated every half second 

# Code Explanation: 
OpenCV.js: This is a JavaScript binding for OpenCV, a library used for real-time computer vision. It allows you to use OpenCV functions in your web applications.
Mat: This is a basic image container in OpenCV. It includes methods for creating an image, accessing pixel values, and more.
VideoCapture: This is a class for video capturing from video files, image sequences or cameras.
cv.cvtColor: This function is used to convert images from one color space to another. Here, it's used to convert the image to grayscale.
cv.GaussianBlur: This function is used to blur an image using a Gaussian filter. It's used here to reduce image noise and reduce detail.
cv.HoughCircles: This function is used to detect circles in an image. It uses the Hough Transform method to find circles.
cv.circle: This function is used to draw a circle. It's used here to draw the detected circles on the image.
cv.imshow: This function is used to display an image in a specified window. Here, it's used to display the processed video frames.

# Code Walkthrough
The code starts by initializing OpenCV.js Mat objects for video frames. These objects are used to hold the video frames that will be processed.
A VideoCapture object is created to capture the video from the video element.
A function named processVideo is defined. This function is the main video processing loop.
Inside processVideo, the current video frame is read and copied to another Mat object.
The copied frame is then converted to grayscale and a Gaussian blur is applied. This is done to reduce image noise and detail, which makes the subsequent circle detection more accurate.
The cv.HoughCircles function is used to detect circles in the blurred frame.
The detected circles are then drawn on the frame using the cv.circle function.
The number of circles detected is displayed in the UI.
The processed video frames are displayed using the cv.imshow function.
The processVideo function is scheduled to run again after a delay, creating a loop that processes the video frames in real time.
Finally, the processVideo function is started by scheduling it to run immediately.

# Further Resources: 
https://docs.opencv.org/3.4/index.html