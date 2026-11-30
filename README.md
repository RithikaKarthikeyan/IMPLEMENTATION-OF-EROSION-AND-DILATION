# IMPLEMENTATION-OF-EROSION-AND-DILATION-USING-OPENCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

---

## Software Required

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (`cv2`)
- NumPy
- Matplotlib

---

## Developed By

- **Name:** RITHIKA K
- **Register No:** 212225040343

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Create a blank image using NumPy.

### Step 3:
Insert text onto the image using OpenCV's text drawing function.

### Step 4:
Display the original image.

### Step 5:
Create a structuring element (kernel) of suitable size using `cv2.getStructuringElement()`.

### Step 6: Image Erosion

- Apply the erosion operation using the created kernel with `cv2.erode()`.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation

- Apply the dilation operation using the same kernel with `cv2.dilate()`.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:
Compare the original, eroded, and dilated images.

---

## Program

### 1. Original Image

```python

# Exp-09 - IMPLEMENTATION OF EROSION AND DILATION
### Designed By : RITHIKA K 
### Register No : 212225040343
import cv2
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'RITHIKA K', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Apply erosion (shrinking effect)
eroded_image = cv2.erode(image, kernel, iterations=1)

# Display the eroded image
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')


# Apply dilation (expanding effect)
dilated_image = cv2.dilate(image, kernel, iterations=1)


# Display the dilated image
plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')

```

## Output

### Original Image with text

<img width="410" height="372" alt="image" src="https://github.com/user-attachments/assets/7769295d-492c-42fc-86fe-7e587f41e6de" />


### Erosion

<img width="411" height="381" alt="image" src="https://github.com/user-attachments/assets/b8ca7154-700f-4d21-b708-72cc373e281d" />


### Dilation

<img width="425" height="377" alt="image" src="https://github.com/user-attachments/assets/3c90a99b-846b-4ce9-b44a-bc3b507d9af1" />


---

## Result

Thus, the morphological operations Erosion and Dilation were successfully implemented using OpenCV. Erosion reduces the boundaries of foreground objects, whereas Dilation expands their boundaries.
