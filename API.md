# Welcome
This is a 가나다 (furniture recommendation application) API document. Here you'll find all the documentation you need to get up and running with our API.

# [YOLOv5](https://github.com/ultralytics/yolov5)
What is Yolo?
YOLO (You Only Look Once) is an algorithm used to detect objects in images or videos. Here's a simplified explanation:
> 1. Dividing the Image: YOLO takes an image and divides it into a grid of smaller cells.
> 2. Predictions in Each Cell: Each cell is responsible for making predictions about objects present in that cell. It predicts bounding boxes (rectangles that surround objects) and the probability of each object belonging to different classes (like "car," "person," etc.).
> 3. Anchor Boxes: YOLO uses pre-defined anchor boxes of different shapes and sizes. It adjusts these anchor boxes to better fit the detected objects.
> 4. Fast and Efficient: YOLO is designed to be fast and efficient. It doesn't need multiple passes or sliding windows to detect objects, which makes it suitable for real-time applications.
> 5. Objectness Score: YOLO assigns an "objectness" score to each predicted bounding box. This score indicates how likely the box contains an object, considering both the presence of an object and the accuracy of the box's position.
> 6. Multi-Scale Detection: YOLO can detect objects of different sizes by using training techniques that consider objects at various scales. This helps it detect both small and large objects effectively.

[YOLOv5](https://github.com/ultralytics/yolov5)
<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/7bb32d83-2d55-4666-80a7-fe48a33cb3aa" width="200" height="200"/></p>


# Color extraction
> 1. Load and prepare the image.
> 2. Apply image processing techniques to extract edges and create a mask.
> 3. Apply the mask to the original image to obtain the foreground.
> 4. Convert the foreground image to RGBA format.
> 5. Replace white pixels with transparency.
> 6. Save the modified image as 'img.png'.
> 7. Perform K-means clustering on the modified image to identify color clusters.
> 8. Get the cluster labels and centroids.
> 9. Calculate the percentage of pixels in each cluster.
> 10. Plot a pie chart to visualize the color distribution.

`import numpy as np`
`import pandas as pd`
`import matplotlib.pyplot as plt`
`import cv2`
`from sklearn.cluster import KMeans`
`import sys`
`from  PIL  import Image`

<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/9a3e0cd2-f93f-4dee-82b9-14c26936eb24" width="300" height="250"/></p>


# Mood Classifier
> 1. Load the color dataset from 'ColorDataset.csv'.
> 2. Print the dataset.
> 3. Extract the 'hsva/h', 'hsva/s', and 'hsva/v' columns from the dataset.
> 4. Normalize the 'hsva/h' values to the range [0, 2π].
> 5. Normalize the 'hsva/s' and 'hsva/v' values to the range [0, 1].
> 6. Combine the normalized values into a new DataFrame.
> 7. Save the new DataFrame to 'scaled_hsv_dataset.csv'.
> 8. Normalize the HSV values provided in the code.
> 9. Calculate the Euclidean distance between the normalized HSV values and each row in the dataset.
> 10. Find the minimum distance and retrieve the corresponding row from the dataset.
> 11. Find the rows in the dataset that have the same key value as the row with the minimum distance.
> 12. Normalize the provided HSV values.
> 13. Calculate the distances using the normalized HSV values and the dataset.
> 14. Find the minimum distance and retrieve the corresponding row from the dataset.

`from sklearn.preprocessing import MinMaxScaler`
`from math import pi`
`import math`

<p align="center"><img src="https://github.com/IMAE-SUN/new_furniture_UI/assets/87661298/fdc7b4ff-24fc-4d0d-a86f-22ace9dc22d1" width="300" height="100"/></p>


## 1. Set-up your server (GPU required) - Install CUDA
If you have CUDA installed, you can skip this step. Otherwise, follow these instructions to install CUDA:

> 1. Visit the NVIDIA website and go to the driver download page.
> 2. Choose the latest driver that matches your graphics card model and operating system.
> 3. Download the driver installer and run it.
> 4. Follow the on-screen instructions to complete the driver installation.
> 5. Next, download the CUDA Toolkit from the NVIDIA developer website.
> 6. Search for the CUDA Toolkit and select the version that matches your operating system.
> 7. Run the CUDA Toolkit installer and follow the instructions to install it.
> 8. After the installation is complete, configure the environment variables by adding the CUDA-related paths to the PATH variable in the system's "Environment Variables" settings.
> 9.To verify the installation, open a command prompt or terminal and run nvcc --version to check the CUDA compiler version.


## 2. Clone the Git Repository (Using Download .zip)
> 1. Go to the repository page on GitHub.
> 2. Click the "Code" button on the repository page.
> 3. Select "Download ZIP" to download the repository as a ZIP file.
> 4. Extract the downloaded ZIP file to your desired location.
> 5. Open a command prompt or terminal and navigate to the project's folder.
> 6. Locate the requirements.txt file in the project's folder and copy it to the project's root directory.
> 7. In the command prompt or terminal, run the following command to install the required packages:  

`pip install -r requirements.txt`

## 3. Clone the Git Repository (Using Command)
To clone our Git repository using the command method, execute the following steps:

> 1. Open a command prompt or terminal.
> 2. Navigate to the directory where you want to clone the repository.
> 3. Run the following command:

`git clone https://github.com/your-username/your-repository.git`

Replace your-username with your GitHub username and your-repository with the name of your repository.

These instructions should guide you through the installation process of our API. If you encounter any issues, please refer to the troubleshooting section or contact our support team for further assistance.

## 4. How to test
run:

`python3 socketHost.py`

then start android studio emulator


## Base requirement (in requirement.txt)
> * gitpython
> * ipython  # interactive notebook
> * matplotlib>=3.2.2
> * numpy>=1.18.5
> * opencv-python>=4.1.1
> * Pillow>=7.1.2
> * psutil  # system resources
> * PyYAML>=5.3.1
> * requests>=2.23.0
> * scipy>=1.4.1
> * thop>=0.1.1  # FLOPs computation
> * torch>=1.7.0  # see https://pytorch.org/get-started/locally (recommended)
> * torchvision>=0.8.1
> * tqdm>=4.64.0
