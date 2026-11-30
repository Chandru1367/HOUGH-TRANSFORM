# Ex-7 : HOUGH-TRANSFORM

## Developed By
Name: Chandru M

Register No: 212224230041

## Aim
To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

## Learning Objective
* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

## Algorithm 

1. Start the program and import the required libraries: OpenCV, NumPy and Matplotlib.

2. Read the input image using cv2.imread() and convert the colour image into a grayscale image using cv2.cvtColor().

3. Detect edges in the grayscale image using the Canny edge detection method with threshold values 50 and 150.

4. Apply Hough Transform using cv2.HoughLinesP() to detect straight lines and obtain their coordinates.

5. Draw the detected lines on the original image using cv2.line() and display the final output using Matplotlib.

## Software Used
* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Load the image using imread() from cv2 module
image = cv2.imread(r"E:\College\THIRD YEAR\5TH SEM\DIPT\chandru.jpg")  # Replace 'image.jpg' with your image path


# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150

# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')

# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)


# Step 6: Draw detected lines on the original image

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line
        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)

# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')

```

## Output
### Original image

<img width="268" height="410" alt="download" src="https://github.com/user-attachments/assets/47a403a7-139c-4486-8eb8-115f6e01c71a" />



### Greyscale image

<img width="268" height="410" alt="download" src="https://github.com/user-attachments/assets/e11a43b6-f1fc-4dfa-9f6a-85e075412d4d" />


### Canny edge detector

<img width="268" height="410" alt="download" src="https://github.com/user-attachments/assets/c4cf7b86-1a22-4b68-98ab-255769fdcd08" />


### Hough Transform

<img width="268" height="410" alt="download" src="https://github.com/user-attachments/assets/10af1875-9e97-4a73-b7f3-e4713978a54c" />



## Result
Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.
