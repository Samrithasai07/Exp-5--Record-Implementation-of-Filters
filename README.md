# Exp-5--Record-Implementation-of-Filters


# Image Smoothing and Sharpening Using OpenCV
# Aim
To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

The program performs the following operations: Read and display an input image Apply Averaging filter Apply Weighted Averaging filter Apply Gaussian filter Apply Median filter Apply Laplacian sharpening using kernel Apply Laplacian operator Display all outputs for comparison

Software Used
Anaconda – Python 3.7 Jupyter Notebook / VS Code OpenCV (cv2) NumPy Matplotlib

# Algorithm
# Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

# Step 2:
Read the input image (e.g., image.jpg).

# Step 3:
Convert the image from BGR to RGB format for display.

# Step 4:
Apply Averaging Filter using cv2.blur().

# Step 5:
Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D().

# Step 6:
Apply Gaussian Filter using cv2.GaussianBlur().

# Step 7:
Apply Median Filter using cv2.medianBlur().

# Step 8:
Apply Laplacian Sharpening using Kernel with cv2.filter2D().

# Step 9:
Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian().

# Step 10:
Display all filtered images using a grid layout for comparison.

# Developed By Name: Samritha R 
# Register No: 212224040286

# Program
# Smoothing Filters
i) Using Averaging Filter
```
import cv2
import matplotlib.pyplot as plt
import numpy as np
image1=cv2.imread("spider.png")
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
kernel=np.ones((11,11),np.float32)/169
image3=cv2.filter2D(image2,-1,kernel)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Average Filter Image")
plt.axis("off")
plt.show()
```
<img width="1167" height="546" alt="image" src="https://github.com/user-attachments/assets/cc6c2fd3-6c45-47e0-bf09-d404e33ac3bc" />

ii) Using Weighted Averaging Filter
```
kernel1=np.array([[1,2,1],[2,4,2],[1,2,1]])/16
image3=cv2.filter2D(image2,-1,kernel1)
plt.imshow(image3)
plt.title("Weighted Average Filter Image")
plt.axis("off")
plt.show()
```
<img width="650" height="618" alt="image" src="https://github.com/user-attachments/assets/217d6661-2640-4983-ac5f-3222f2c69801" />

iii) Using Gaussian Filter
```

gaussian_blur=cv2.GaussianBlur(image2,(33,33),0,0)
plt.imshow(gaussian_blur)
plt.title("Gaussian Blur")
plt.axis("off")
plt.show()
```
<img width="617" height="627" alt="image" src="https://github.com/user-attachments/assets/973d7bd5-c2e1-412e-839b-580758ada16b" />

iv)Using Median Filter
```
median=cv2.medianBlur(image2,13)
plt.title("Median Blur")
plt.axis("off")
plt.show()
```
<img width="660" height="571" alt="image" src="https://github.com/user-attachments/assets/adc68826-3406-4436-9ee8-b696645521e0" />

3. Sharpening Filters
i) Using Laplacian Linear Kernal
```
kernel2=np.array([[-1,-1,-1],[2,-2,1],[2,1,-1]])
image3=cv2.filter2D(image2,-1,kernel2)
plt.imshow(image3)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()
```
<img width="690" height="612" alt="image" src="https://github.com/user-attachments/assets/3f9004b7-fa57-4184-ac2d-18d687d8ec7e" />

ii) Using Laplacian Operator
```
laplacian=cv2.Laplacian(image2,cv2.CV_64F)
plt.imshow(laplacian)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()
```
<img width="607" height="605" alt="image" src="https://github.com/user-attachments/assets/f3e73154-e294-4da6-9c42-f5f5d5cb3c87" />

# Result
Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
