# 🎥 Real-Time Face Detection using OpenCV

## 📌 Overview
This project implements real-time face detection using Python and OpenCV.  
The system captures live video from the webcam and detects human faces, drawing bounding boxes (rectangles) around them.

## 🎯 Problem Statement
Implement face detection using real-time video and draw bounding boxes around detected faces.  

## 🛠️ Technologies Used
- Python 3  
- OpenCV (cv2)  
- Haar Cascade Classifier  

## ⚙️ Features
- Real-time webcam face detection  
- Detects multiple faces simultaneously  
- Draws rectangles (bounding boxes) around faces  
- Simple and efficient implementation  

## Code
```import cv2

face_cascade=cv2.CascadeClassifier(
    cv2.data.haarcascades +"haarcascade_frontalface_default.xml"
)

if face_cascade.empty():
    print("Error: Haar Cascade file not loaded.")
    exit()

cap=cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Webcam not opening. Try changing 0 to 1.")
    exit()

print("Webcam started. Press 'q' to quit.")

while True:
    ret,frame=cap.read()

    if not ret:
        print("Error: Frame not captured.")
        break

    gray=cv2.cvtColor(frame,cv2.COLOR_BGR2GRAY)

    faces=face_cascade.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=5,
        minSize=(30, 30)
    )

    for (x,y,w,h) in faces:
        cv2.rectangle(frame,(x,y),(x+w,y+h),(0,255,0),2)

    cv2.imshow("Real-Time Face Detection",frame)

    if cv2.waitKey(1)&0xFF==ord("q"):
        break

cap.release()
cv2.destroyAllWindows()
