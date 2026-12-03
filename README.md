# Workshop 4 – Coin Detection Using OpenCV in Python

## NAME : BAVYA SRI B
## REG NO : 212224230034

## Aim

To write a Python program using OpenCV and NumPy to detect and count coins in an image using image processing techniques. The program performs grayscale conversion, noise reduction, edge detection, contour extraction, and coin identification to detect coins and display the total number of coins present in the image.

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, Matplotlib, and OS.

### Step 2:
Load the input coin image using `cv2.imread()`.

### Step 3:
Check whether the image is loaded successfully. If the image is unavailable, raise a FileNotFoundError.

### Step 4:
Convert the original image into grayscale using `cv2.cvtColor()`.

### Step 5:
Apply Gaussian Blur using `cv2.GaussianBlur()` to reduce noise and smooth the image.

### Step 6:
Perform edge detection using the Canny edge detection algorithm with threshold values of 30 and 150.

### Step 7:
Extract external contours from the detected edges using `cv2.findContours()`.

### Step 8:
Create a copy of the original image to display the detected coins.

### Step 9:
Calculate the area of each contour using `cv2.contourArea()` and filter out small contours with an area less than 300 to eliminate noise.

### Step 10:
Calculate the minimum enclosing circle for each valid contour using `cv2.minEnclosingCircle()`.

### Step 11:
If the detected contour radius is greater than 15, consider it a coin, increment the coin count, and draw a green circle around it.

### Step 12:
Display the coin number on each detected coin using `cv2.putText()`.

### Step 13:
Print the total number of coins detected.

### Step 14:
Display the original image and the detected coin image for comparison.

### Step 15:
Display the original image, grayscale image, blurred image, edge detection image, and final coin detection output.

## Program

### Developed By

Name: BAVYA SRI B  
Register No: 212224230034

### 1. Coin Detection Using OpenCV

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

image_path = r"D:\Screenshots\coin.webp"

# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

contours, _ = cv2.findContours(
    edges.copy(),
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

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
        cv2.circle(
            output,
            (int(x), int(y)),
            int(radius),
            (0, 255, 0),
            2
        )
        cv2.putText(
            output,
            f"{coin_count}",
            (int(x - 10), int(y + 10)),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            (0, 0, 255),
            2
        )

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

## Output

<img width="1295" height="575" alt="image" src="https://github.com/user-attachments/assets/10a0ad5d-c283-40da-a4f0-14a5b06a2951" />

<img width="1380" height="317" alt="image" src="https://github.com/user-attachments/assets/6fb68d30-886f-414f-88d6-21358ac9b456" />

## Result

Thus, coins are successfully detected and counted from the input image using OpenCV and NumPy. Image preprocessing, Gaussian blurring, Canny edge detection, contour extraction, and minimum enclosing circle techniques are used to identify coins, highlight them with green circles, assign numbers, and display the total number of coins detected.
