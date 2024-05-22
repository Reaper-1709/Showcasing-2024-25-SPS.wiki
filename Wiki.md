# Welcome to the Showcasing-2024-25-SPS Wiki!

Here, you can find:

- What we wish to make.
- How far we have reached.
- What is left to be made.
- Content for our team members to make charts.

## Goal:
The goal of this repository is to **_create exhibits related to Robotics and AI_** for showcasing at the 25th Annual Pauline's Day at Saint Paul's School.

### Exhibits include:
1. **Emotion-Detecting AI which has:**  
   - A Display (or laptop screen) that:
     - Turns on when you smile (or show a positive emotion).
     - Displays your current emotion using an emoji.
     - Side-panel recommends songs and movies based on your mood.
   
2. **A Mood-Based Lighting System.**

## Progress (As of 22/05/2024):
- The base emotion detection model backend is nearly ready.
- The flask web server is WIP.
- Arduino lighting code is there, but untested as of yet.

## Remaining Work (As of 22/05/2024):
- Rough edges and bugs to be fixed.
- Song suggestion system.
- Making the web server fully functional.
- (maybe) Improving accuracy of FER model.

## Content for Making Charts:
Note:
-	All content should be put on charts only after it is verified.
-	Illustrations may be shared by us via link or by you using a rough sketch.
-	You have the independence to style and decorate the charts.

How it works:
1.	The image is inputted using a webcam.
2.	A video consists of several images displayed one after the other. These images are called frames. Thus, the second step is extraction of frames.
3.	Each individual frame is grayscaled (converted to black-and-white form) to reduce processing time (This step is not necessary).
4.	All faces are detected, and a rectangle is drawn on the output screen
5.	Features are extracted as data (Facial patterns).
6.	This data is used as input for the CNN (convolutional Neural Network).
7.	The inputted data is processed.
8.	The output (emotion) is displayed on the screen as an emoji.
9.	The emotion is passed in to the recommendation algorithms and music and movies are displayed on the side panel in the screen.
10.	The output is sent to Arduino uno using PySerial.
11.	 The Arduino has predefined functions which change the color of the LEDs. 

Other contents (Questions given by mam):
-	Please send the image of the questions on WhatsApp, so the content can be provided by us.
-	Corrections would be made to this content by Dharmik and the remaining content will be provided later on.

