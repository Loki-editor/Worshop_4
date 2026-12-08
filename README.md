# WORKSHOP-4 : COIN DETECTION USING OPENCV IN PYTHON
### Developed By : LOKESH S
### Register Number : 212224240079
### AIM
To detect and count coins in an image using OpenCV in Python by applying image processing techniques such as grayscale conversion, Gaussian blurring, Canny edge detection, and contour detection.
### PROCEDURE
1. Import the required libraries such as OpenCV (cv2), NumPy, and Matplotlib.
2. Load the input image containing coins using cv2.imread().
3. Convert the original image into a grayscale image using cv2.cvtColor().
4. Apply Gaussian Blur to reduce noise and smooth the image.
5. Use Canny Edge Detection to identify the boundaries of the coins.
6. Detect contours in the edge-detected image using cv2.findContours().
7. Calculate the area of each contour and filter out smaller contours to remove noise.
8. Use cv2.minEnclosingCircle() to identify the circular regions representing coins.
9. Count the detected coins and draw green circles around them.
10. Display the original image, grayscale image, blurred image, edge-detected image, and final coin detection result using Matplotlib.

### PROGRAM : 
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os
image_path = "3.jpeg"
# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)
contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")
plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```
### OUTPUT :
<img width="797" height="400" alt="image" src="https://github.com/user-attachments/assets/db590c8c-c664-4a03-8d16-478a68020887" />


<img width="799" height="188" alt="image" src="https://github.com/user-attachments/assets/bce876cd-1af8-4984-a356-b92812a9e446" />




### RESULT
Thus, the coins in the input image were successfully detected and counted using OpenCV in Python. The detected coins were highlighted with green circles, and the total number of coins was displayed in the output image.
