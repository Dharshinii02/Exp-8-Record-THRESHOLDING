# Thresholding Using Python and OpenCV

## Aim
To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

## Software Required
1. Anaconda – Python 3.7
2. OpenCV
3. NumPy
4. Matplotlib

## Algorithm

**Step 1:** Import the necessary Python packages.

**Step 2:** Read the input image and convert it into a grayscale image.

**Step 3:** Apply Global Thresholding to segment the image.

**Step 4:** Apply Adaptive Thresholding to segment the image.

**Step 5:** Apply Otsu's Thresholding method to obtain the optimal global threshold.

**Step 6:** Display the original image and all the segmented images.

## Program

**Developed By:** Dharshini J
**Register Number:** 212224240036

```python
# Load the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the image and convert to grayscale
image = cv2.imread('my image.jpg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Display the original image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

# Adaptive Thresholding
adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# Otsu's Thresholding
_, otsu_thresholded = cv2.threshold(
    gray_image, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Display Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Display Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Display Otsu's Thresholding
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Display all results
plt.tight_layout()
plt.show()
```

## Output

### 1. Original Image

<img width="165" height="212" alt="image" src="https://github.com/user-attachments/assets/fa1049e6-6740-43fd-a729-d9fba9480d60" />


### 2. Global Thresholding

<img width="223" height="235" alt="image" src="https://github.com/user-attachments/assets/a034ff0d-894f-4c6e-8c3f-6ed07851d9de" />


### 3. Adaptive Thresholding
<img width="233" height="250" alt="image" src="https://github.com/user-attachments/assets/797ab6fc-f0c3-4c92-ad26-f897f7d7b84f" />



### 4. Optimum Global Thresholding Using Otsu's Method

<img width="215" height="242" alt="image" src="https://github.com/user-attachments/assets/6de4205b-02e7-4a36-9ec6-d13137afa6fd" />


## Result

Thus, the input image was successfully segmented using Global Thresholding, Adaptive Thresholding, and Optimum Global Thresholding (Otsu's Method) using Python and OpenCV.
