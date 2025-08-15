# CenterStage: Real-Time Zoomed Video Feed with Face and Eye Tracking

# Overview

CenterStage is a real-time video processing tool built using OpenCV that provides a zoomed-in, dynamic video feed. It detects faces and eyes, adjusting the zoom and focusing on the center of the detected facial features. The application offers interactive controls for adjusting the zoom level in real-time using a slider, and also provides features like cropping, scaling, and adjusting the aspect ratio of the output video.

# Features

* Real-time Face & Eye Detection: Uses OpenCV's Haar cascades to detect faces and eyes in the video stream.

* Zoom Control: Adjust the zoom level dynamically using a slider.

* Dynamic Centering: Tracks the position of the face and eyes and dynamically adjusts the frame to keep them centered.

* Aspect Ratio Adjustment: Resize the captured video to a custom aspect ratio.

* Cropping and Padding: Crops and pads the image to maintain the target aspect ratio, providing a professional crop for centered zoom effects.

* Interactive Interface: Simple slider to control zoom level during runtime.

# Requirements

To run this project, you'll need to install the following dependencies:

* Python (3.x recommended)

* OpenCV (opencv-python)

Install the required packages using pip:

>pip install opencv-python numpy

# How It Works

1. Face and Eye Detection:

* The program uses OpenCV’s pre-trained Haar Cascade classifiers to detect faces and eyes in the video stream.

* It then calculates the center of these detected features and uses that as a reference point to zoom into.

2. Zoom Functionality:

* A global zoom variable (zooml) is dynamically updated using the Trackbar (slider) created with OpenCV's GUI functions.

* As the zoom level changes, the region of interest (ROI) in the video feed is adjusted accordingly.

3. Aspect Ratio and Resizing:

* The video feed is resized to fit a target aspect ratio, which can be dynamically adjusted. The image is also padded or cropped to maintain the correct size.

4. User Controls:

* A slider is displayed on the OpenCV window, allowing the user to control the zoom level in real-time.

* The program will continue running until the ESC key is pressed.

# Running the Application
Step 1: Set up the Camera

Ensure that you have a camera (webcam) connected to your computer. The application will access the default camera to stream video.

Step 2: Run the Application

To run the application, execute the Python script:

>python centerstage.py

This will open a video window titled "CenterStage" where you will see the live camera feed. You can interact with the Zoom slider in the window to adjust the zoom level in real-time.

Step 3: Adjust Zoom

Use the zoom slider (located at the bottom of the video window) to adjust the zoom level. The face and eye detection will automatically adjust the crop and zoom in on the center of the detected features.

Step 4: Exit the Application

Press the ESC key to close the video feed and exit the application.

Code Explanation
1. Face and Eye Detection

* OpenCV’s Cascade Classifiers are used for detecting faces and eyes in each frame of the video.

>face = face_cascade.detectMultiScale(img, CasScale, 5)
 eyes = eye_cascade.detectMultiScale(img, CasScale, 5)

If faces or eyes are detected, the program calculates the center of these features and updates the region of interest (ROI) for zooming.

2. Dynamic Zoom Adjustment

* The zoom level is dynamically updated using the Trackbar (slider). The region of interest (ROI) is cropped accordingly.

>zooms = np.array(pos + Csize * zooml / 100, int)
 zoome = np.array(pos + Csize - Csize * zooml / 100, int)
 img = Crop(img, zooms, zoome)

The zoom level (zooml) is used to adjust the area being shown on screen.

3. Aspect Ratio Adjustments

* The application scales the captured video to a custom aspect ratio.

>img = changeRatio(img, Osize)

It also handles padding or cropping the image to ensure the output size remains consistent with the target aspect ratio.

4. Cropping Function

* The Crop function ensures that the desired portion of the video feed is retained, based on the calculated zoom level.

>def Crop(img, start, end):
    # Function to crop the image based on calculated start and end positions
    return img[starty:endy, startx:endx]

5. Real-time Feed Display

* The processed image is flipped horizontally and displayed in the OpenCV window. The application continuously updates the feed and waits for user input to adjust zoom or exit.

>img = cv.flip(img, 1)
 cv.imshow("CenterStage", img)

# Customization

* Zoom Speed: You can modify the zoom interaction by adjusting the values in the zooml variable.

* Aspect Ratio: The aspect ratio is set to 4:3 by default, but you can modify the Crop_Ratio or Crop_Aspect variables to fit other sizes.

* Threshold for Zoom: The Thres value controls the minimum distance for the zoom adjustment, and can be fine-tuned to adjust responsiveness.

# Limitations

* Performance: The real-time processing may require a decent CPU, and performance can degrade with higher resolutions or slower machines.

* Lighting Conditions: Face and eye detection accuracy may vary depending on the lighting and the quality of the webcam.

* Zoom Quality: When zooming in heavily, there may be a loss of detail or blurriness due to the scaling of the image.


# Contact

For any questions or issues, feel free to contact me.