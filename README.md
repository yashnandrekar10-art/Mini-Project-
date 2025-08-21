# EVERYBODY-WILL-READ 
import cv2
import numpy as np

# Load the image
img = cv2.imread("notebook.jpg")

# Convert to grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Apply edge detection
edges = cv2.Canny(gray, 50, 150, apertureSize=3)

# Detect lines using Hough Transform
lines = cv2.HoughLinesP(edges, rho=1, theta=np.pi/180, threshold=100,
                        minLineLength=200, maxLineGap=10)

# Draw the detected lines
if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = line[0]
        cv2.line(img, (x1, y1), (x2, y2), (0, 0, 255), 2)

# Show result
cv2.imshow("Detected Lines", img)
cv2.waitKey(0)
cv2.destroyAllWindows()

# ---- For CNC coordinates ----
if lines is not None:
    print("Detected line coordinates (x1,y1,x2,y2):")
    for line in lines:
        print(line[0])
