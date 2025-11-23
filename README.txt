1. Overview
The Air Mouse is a Human-Computer Interaction (HCI) application that allows users to control their computer cursor using hand gestures in mid-air. By leveraging Computer Vision (OpenCV) and Machine Learning (MediaPipe), the system tracks the user's index finger to move the mouse and detects a "pinch" gesture to perform clicks. This project eliminates the need for physical hardware, offering a touchless, hygienic, and accessible interface.
2. Features
Real-Time Tracking: utilizes the webcam to track hand movements with low latency.

Cursor Control: Maps the coordinates of the Index Finger tip to the screen resolution.

Gesture Clicking: Recognizes a "Pinch" gesture (Index + Thumb) to trigger a left mouse click.

Jitter Reduction: Implements a smoothing algorithm to ensure the mouse moves fluidly, compensating for natural hand tremors.

Visual Feedback: Draws the hand skeleton and landmarks on the video feed for debugging and user feedback.
3. Installation and Setup
Clone the repository
git clone
Install Dependencies:
Install the required packages
Before running the project, make sure the necessary Python modules are available in your environment. Use the following command to pull in all third party dependencies:
pip install opencv-python mediapipe pyautogui numpy
Run the application
python airmouse.py
4. Project Structure
AirMouse/
airmouse.py                
README.txt              
REPORT.txt       
5. Code Logic Review
The application follows a linear processing pipeline inside an infinite loop:
A. Initialization
MediaPipe Hands: Configured for video streaming (static_image_mode=False) with a maximum of 2 hands.
PyAutoGUI: Captures the screen resolution (W, H) to map coordinates later.
B. Frame Processing
Capture: Reads a frame from the webcam.

Mirror: Flips the image horizontally (cv2.flip) so the user's movement feels intuitive (like a mirror).

Convert: Changes color space from BGR (OpenCV default) to RGB (MediaPipe requirement).
C. Hand Tracking & Mapping
The model detects 21 3D landmarks on the hand.

Index Finger Tip : Used for X, Y positioning.

Thumb Tip : Used for distance calculation.

Mapping: The code converts the webcam frame coordinates to the actual monitor resolution coordinates.

D. Action Execution
Smoothing: Uses the formula to prevent cursor shaking.
Click Detection: Calculates the Euclidean Distance between the Thumb and Index finger.If distance < 0.05: pyautogui.click() is triggered.
6. Error Handling
The code includes specific mechanisms to handle runtime issues:
Camera Failure: Checks if not success: immediately after reading the camera. If the frame is empty, it skips the iteration rather than crashing.

Resource Management: Uses video_capture.release() and cv2.destroyAllWindows() at the end to ensure the camera is freed up for other applications when the script closes.

Safety Protocol: The specific use of image.flags.writeable = False prevents accidental memory modification during the MediaPipe inference process, ensuring thread safety.
7. Example Output
Console Output:
Press 'q' to quit the video stream.
Visual Output : A window titled "Air Mouse" appears.
Green Lines: Represent the connections  between finger joints.
Red Dots: Represent the landmarks (joints/fingertips).
Interaction: As you move your hand, your actual Windows/Mac/Linux cursor moves simultaneously. When you pinch, a click is registered on your desktop.
