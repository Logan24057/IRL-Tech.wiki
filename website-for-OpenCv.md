

# the current website is useing outdated code so it will have to be fixed for it to be used with the current 


# OpenCV website info
   ## HTML Structure:
       ###  The webpage is structured using HTML,
###         containing various elements like headings, buttons, canvases, and containers.
###         It includes links to Google Fonts for styling purposes.

  ##  CSS Styling:
       ###  CSS is used to style the elements on the webpage, defining colors, fonts,
###         layouts, and other visual properties.

   ## JavaScript Functions:
###         takeSnapshot(): Captures a snapshot from the webcam feed and displays it on a canvas.   
###         It also attempts to count circles in the snapshot (placeholder function).
###         onOpenCvReady(): Called when OpenCV.js is loaded and ready. It initializes the webcam,
###         captures the video feed, and starts processing it.
###         applyTransformations(frame): Applies grayscale and Gaussian blur transformations to a video frame using 
###         OpenCV.js.processing(video): Starts processing the video feed captured from the webcam.
###         It reads frames, applies transformations, detects circles, draws them on the frame, and updates the UI.
###         getCircleCount(): Placeholder function to count circles in the snapshot.
###         This function is expected to be replaced with actual circle detection logic.
###         displayInstructionBox(value): Displays an instruction box based on the selected option.
###         It's currently set up as a placeholder and can be expanded for specific instructions.

   ## User Interface:
       ###  Buttons: Users can take snapshots and refresh the page.
###         Circle Count Box: Displays the number of circles detected in the snapshot (currently a placeholder).
###         Canvases: Used for displaying snapshots, processed video frames, and detected circles.

   ## Video Processing:
     ###    The processing(video) function continuously processes video frames from the webcam feed.
###         It applies transformations, detects circles using the Hough Circle Transform,
###         draws them on the frame, and displays the processed frames.

    ##Interaction:
   ###      The takeSnapshot() function allows users to capture snapshots from the webcam feed.
###         The webpage also includes an instruction box 
###         that can display different instructions based on user selections (placeholder functionality).

   ## Error Handling:
  ###       Basic error handling is implemented, logging any errors that occur during webcam access.