# Purpose
The goal of using OpenCV is to ultimately identify pogs, what pog it is, and if a pog is flipped or not. This is ultimately for Poke Pucks, for its live games so that it can be streamed. 

# Setup

Download or fork all code within the OpenCV folder.

Open VSCode

Download node_modules with ‘npm i’.

An error will be listed however this will not cause issues later

Run server with ‘node server.js’.

# Operating Instructions
The server will be on port 3000, use “ http://localhost:3000/ ” to view the hosted server.

When on the server, you will be asked if you want to allow this page to use your camera. Select the desired camera, then click allow, within a few seconds, the cameras will start to display their feed.

The top left camera is a live feed with no filters.

The top right camera is a filtered feed, that shows the user exactly what is being used in the process of detecting circles; It is updated every half second.

The bottom left camera is a filtered feed, that shows the user the results of detecting circles without any other filters; It is updated every half second.

# Code Explanation
| Snippet| Explanation |
| -------- | ------- |
| OpenCV.js| This is a JavaScript binding for OpenCV, a library used for real-time computer vision. It allows you to use OpenCV functions in your web applications.|
| Mat| This is a basic image container in OpenCV. It includes methods for creating an image, accessing pixel values, and more.|
| VideoCapture| This is a class for video capturing from video files, image sequences or cameras.. |
| cv.cvtColor| This function is used to convert images from one color space to another.|
| cv.GaussianBlur| This function is used to blur an image using a Gaussian filter. |
| cv.HoughCircles| This function is used to detect circles in an image. It uses the Hough Transform method to find circles. |
| cv.circle| This function is used to draw a circle.|
| cv.imshow| This function is used to display an image in a specified window.|

# OpenCV Library Info
 OpenCV can't run imported libraries due to an error.  	

 the OpenCV library can be found in the script folders in OpenCV   	


# Further Resources
https://docs.opencv.org/3.4/index.html