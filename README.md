# RealSense D415 3D Point Cloud Click Tool

This project uses the Intel RealSense D415 depth camera to extract real-time 3D world coordinates (X, Y, Z) from any point in the camera view by clicking on the video stream.

## Features
- Live RGB and Depth streaming
- Click on any pixel to get 3D coordinates
- Depth to 3D conversion using Intel RealSense SDK
- Aligned depth and color frames for accurate mapping
- Real-time visualization using OpenCV


## Installation
`pip install opencv-python numpy pyrealsense2`

## How to Run
python3 3D.py

## Usage
- Run the script
- A live camera window will open
- Click on any point in the image
- The terminal will print pixel coordinates
- The 3D coordinates (X, Y, Z in meters) will be displayed on the image

## How It Works
- Captures synchronized RGB and depth frames
- Aligns depth frame with color frame
- Reads depth value at clicked pixel
- Converts 2D pixel + depth into 3D point using rs2_deproject_pixel_to_point()


## Example Output
Clicked pixel: (320, 240)

<img width="640" height="480" alt="Live Stream - Click for 3D Coordinates_screenshot_26 06 2026" src="https://github.com/user-attachments/assets/2b2a77da-5367-48eb-9420-dc7357665507" />


