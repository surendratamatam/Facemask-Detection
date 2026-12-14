# 😷 Face Mask Detector using Python

Real-time face mask detection using OpenCV, TensorFlow/Keras and MobileNetV2.
Developed and maintained by **SURENDRA BABU TAMATAM**. Originally started as a B.Tech (Computer Science Engineering and Information Technology) mini project at Sree Vidyanikethan Engineering College, 2022–23.

![Demo](assets/demo.gif)

## ✨ Features
- Real-time detection from a webcam
- Two-stage pipeline: face detection, then mask classification
- Green box for "with Mask", red box for "No Mask", with confidence percentage
- Press `q` to quit

## 🧠 How It Works
1. **Face detection**: OpenCV DNN (SSD with ResNet-10 backbone) locates faces in each frame
2. **Preprocessing**: crop the face, convert BGR to RGB, resize to 224×224, normalize
3. **Classification**: a MobileNetV2-based CNN predicts *with mask* or *no mask*
4. **Display**: draw the bounding box and label with the probability

![Block Diagram](docs/block_diagram.png)

## 📸 Results
| Without Mask | With Mask |
|---|---|
| ![Without mask](assets/before_mask.png) | ![With mask](assets/after_mask.png) |

## 🛠️ Tech Stack
Python · TensorFlow/Keras · OpenCV · NumPy · imutils

## 📂 Project Structure
```
face-mask-detector/
├── detect_mask.py        # real-time detection script
├── requirements.txt
├── models/               # trained mask model + face detector files
├── dataset/              # dataset links
├── docs/                 # project report and block diagram
└── assets/               # screenshots and demo
```

## 🚀 Getting Started

**Requirements:** Python 3.8+ and a webcam.

```bash
git clone https://github.com/YOUR-USERNAME/face-mask-detector.git
cd face-mask-detector
python -m venv venv
venv\Scripts\activate          # Windows  (Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
python detect_mask.py
```

Press `q` in the video window to quit.

## 📊 Datasets
See [dataset/README.md](dataset/README.md).

## 🔮 Future Scope
- Detect mask types (N95, cloth, face shield) and mask fit
- Social distancing and crowd density monitoring
- Web interface using Flask
- Alerts, logging and access-control integration
- Cloud deployment and remote monitoring

## 📄 Full Report
[Mini Project Report (PDF)](docs/Mini_Project_Report.pdf)

## 👤 Author
**TAMATAM SURENDRA BABU**
[GitHub](https://github.com/surendratamatam) · [LinkedIn](https://www.linkedin.com/in/surendra-babu-tamatam-042180219/) · your.royalsurendra853@gmail.com

## 🙏 Acknowledgements
The approach is based on the PyImageSearch face mask detection tutorial and
[chandrikadeb7/Face-Mask-Detection](https://github.com/chandrikadeb7/Face-Mask-Detection).

## 📜 License
Released under the [MIT License](LICENSE).
