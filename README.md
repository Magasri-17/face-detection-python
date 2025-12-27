# Face Detection and Labeling System

## 📌 Description
A Python-based computer vision application that detects human faces from images using OpenCV.  
The system identifies faces using a Haar Cascade classifier, labels the detected faces, and organizes the detected images into folders for easy management and further analysis.  

This project demonstrates practical applications of image processing and computer vision.

## 🛠 Technologies Used
- Python  
- OpenCV  
- NumPy  
- Haar Cascade Classifier  

## ✨ Features
- Detects human faces from images  
- Labels detected faces automatically  
- Can organize detected images into folders  
- Beginner-friendly and extendable  
- Ready for real-world applications like attendance or security systems  

## 📁 Project Structure
```
face-detection-python/
│
├── Face detection.py                # Main Python script
├── haarcascade_frontalface_default.xml.xml  # Face detection model
├── README.md                        # Project documentation
├── sample_images/                   # Optional input images
└── output/                          # Optional output folder for detected faces
```

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Magasri-17/face-detection-python.git
cd face-detection-python
```

### 2️⃣ Install Required Libraries
```bash
pip install opencv-python numpy
```

## ▶️ How to Run the Project
```bash
python "Face detection.py"
```
> Make sure the Haar Cascade XML file is in the same directory as the Python file.

## 🧠 How It Works
1. Load the Haar Cascade face detection model  
2. Read the input image  
3. Convert the image to grayscale  
4. Detect faces using OpenCV  
5. Draw rectangles and labels on detected faces  
6. Display/save the output image  

## 📌 Use Cases
- Face recognition systems (base module)  
- Attendance systems  
- Security and surveillance applications  
- Computer vision learning projects  
- Academic mini / final year projects  

## 🚀 Future Enhancements
- Real-time face detection using webcam  
- Face recognition with a dataset  
- Automatic folder creation per person  
- GUI-based interface  
- Integration with machine learning models  

## 👩‍💻 Author
**Magasri C**  
Computer Science Engineering Student  
GitHub: https://github.com/Magasri-17

## 📄 License
This project is open-source and available for educational purposes.
