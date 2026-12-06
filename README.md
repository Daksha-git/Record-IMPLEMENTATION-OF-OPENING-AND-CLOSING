# Record-IMPLEMENTATION-OF-OPENING-AND-CLOSING

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
Import the necessary packages


### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing operation

 
## Program:

### NAME : DAKSHA C
### REF NO : 212224230048
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'DAKSHA', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')
plt.show()

```
## Output:

### Display the input Image

<img width="366" height="345" alt="Screenshot 2026-12-06 174904" src="https://github.com/user-attachments/assets/f8cb27e1-0c41-4e3e-bc89-5fb3dbe8d3ca" />


### Display the result of Opening
<img width="347" height="345" alt="Screenshot 2026-12-06 174909" src="https://github.com/user-attachments/assets/a70a05ac-5d49-406d-80bb-9dcc785e1f7c" />



### Display the result of Closing
<img width="332" height="348" alt="Screenshot 2026-12-06 174914" src="https://github.com/user-attachments/assets/2ce9b1ac-6eb3-4a41-8117-bcfc0bfafabd" />



## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
