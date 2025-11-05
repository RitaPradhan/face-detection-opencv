# face-detection-opencv
🧠 Face Detection using Python & OpenCV

This project detects human faces in real-time using Haar Cascade Classifier with Python and OpenCV. It can process images, videos, or webcam streams.

🚀 Features

Real-time face detection

Works with images, videos, or webcam

Simple and lightweight (uses Haar Cascade)

🧰 Requirements

Create a file named requirements.txt:

opencv-python
numpy


Install dependencies:

pip install -r requirements.txt

▶️ How to Run

1. Clone the repo

git clone https://github.com/your-username/face-detection.git
cd face-detection


2. Run detection

python face_detection.py


Use webcam by default, or:

python face_detection.py --image path/to/image.jpg
python face_detection.py --video path/to/video.mp4

💻 face_detection.py
import cv2, argparse

face_cascade = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')

parser = argparse.ArgumentParser()
parser.add_argument('--image')
parser.add_argument('--video')
args = parser.parse_args()

def detect_faces(frame):
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = face_cascade.detectMultiScale(gray, 1.1, 5)
    for (x,y,w,h) in faces:
        cv2.rectangle(frame, (x,y), (x+w,y+h), (0,255,0), 2)
    return frame

if args.image:
    img = cv2.imread(args.image)
    cv2.imshow('Face Detection', detect_faces(img))
    cv2.waitKey(0)
elif args.video:
    cap = cv2.VideoCapture(args.video)
else:
    cap = cv2.VideoCapture(0)

if not args.image:
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret: break
        cv2.imshow('Face Detection', detect_faces(frame))
        if cv2.waitKey(1) & 0xFF == ord('q'): break
    cap.release()

cv2.destroyAllWindows()

📸 Model

Uses haarcascade_frontalface_default.xml (available in OpenCV’s data folder).

📝 License

MIT License – free to use and modify.
