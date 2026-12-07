# WORKSHOP 3 – Canny Edge Detection
# NAME : ABHINAV GURU R
# REG NO : 212225040009
# Aim
To detect edges in an image using the Canny Edge Detection technique with OpenCV and display both the original image and the detected edges.
# Requirements
- Python
- Jupyter Notebook
- OpenCV (cv2)
- Matplotlib
- Input image (me.jpeg)
# Steps
1. Open Jupyter Notebook.
2. Import the required libraries, OpenCV and Matplotlib.
3. Read the input image (me.jpeg) in grayscale format.
4. Apply Gaussian Blur to the image to reduce noise.
5. Apply the Canny Edge Detection algorithm using threshold values of 50 and 150.
6. Display the original grayscale image.
7. Display the detected edges.
# Algorithm
Input Image
     ↓
Convert Image to Grayscale
     ↓
Apply Gaussian Blur
     ↓
Canny Edge Detection
     ↓
Display Original Image
     ↓
Display Detected Edges
# PROGRAM
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('abi.jpeg', cv2.IMREAD_GRAYSCALE)

blurred = cv2.GaussianBlur(img, (5, 5), 0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10, 5))
plt.subplot(121), plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')

plt.subplot(122), plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')

plt.show()
```
# OUTPUT

**Original Image**

<img width="320" height="522" alt="image" src="https://github.com/user-attachments/assets/e1b1d1e0-99a5-428c-90a5-a199317766e6" />


**Detected Edges**

<img width="321" height="488" alt="image" src="https://github.com/user-attachments/assets/6ff2c2f5-886b-4c89-bfe0-ccbf5c35d079" />





# RESULT
THUS, the edges in the input image were successfully detected using the Canny Edge Detection technique with OpenCV.
