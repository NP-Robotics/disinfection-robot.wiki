# How to run:

There are two ways to get the project up and running on your machine.

The first way is to install Docker Desktop and clone the docker image. Using some docker commands, you can run the project easily.

The second way is to clone the repository as per the instructions in README.md on Github. Always use a virtual environment to install dependencies and run your project.

# Important tools used:

Learn how to utilise the tools below.

Yarn: package manager

Docker: run the project on any machine via a Docker image

React.js: framework to build the website

Robot Operating System (ROS): provide robot functionalities (eg. mapping and navigation)

Flask: provide website functionalities (eg. mask and temperature screening) built using Python

Tensorflow: library for machine learning 

OpenCV: library for image manipulation

pyrealsense2: library for Realsense D455 depth camera

# Project structure explanation:

In the root directory, "server.js" enables the server for the sign in/out function. "package.json" shows all the dependencies that the project needs.

The "api" folder holds the files necessary for the Hikvision and Realsense cameras. The 'model" folder holds the computer vision models used to detect faces, masks, and people. "app.py" is where the Flask api serves the React.js web app. "main.py" is for face and mask detection. "mask_rcnn.py" detects people. "realsense_camera.py" is a class to enable the Realsense camera to work in Python. "temperature.py" allows the correct colour to show up in the web app based on the temperature detcted, since the temperature data is not able to be extracted from the Hikvision camera.

The "src" folder holds the main source code for the web app. "assets" hold images, mp3 files, etc. "components" holds reusable components throughout the web app like headers and siders. The "GlobalVariable.js" is important as it defines the correct IP addresses based on setup (different routers, ROS bases, and cameras). The "pages" folder holds the different pages in our web app that users can navigate to. Each page is defined by .jsx and .css files. "App.js" and "index.js" are important files to run the web app but you can go read up on what they do on your own. "useToken.js" provides new users session tokens that they use to remain authenticated.













