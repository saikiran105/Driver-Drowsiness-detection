# Driver Drowsiness Monitoring System

A real-time driver drowsiness detection system using **Computer Vision** and **Machine Learning** to enhance road safety by identifying signs of driver fatigue.

## 📋 Overview

This system monitors driver behavior using facial landmarks and eye-tracking algorithms to detect drowsiness in real-time. It uses:
- **Eye Aspect Ratio (EAR)** - Detects closed eyes
- **Mouth Aspect Ratio (MAR)** - Detects yawning
- **dlib** - For face and facial landmark detection
- **SVM Classifier** - Trained model for drowsiness classification
- **Firebase** - For real-time data logging and monitoring

## 🎯 Features

- ✅ Real-time webcam-based drowsiness detection
- ✅ Eye closure tracking with EAR calculation
- ✅ Yawn detection with MAR calculation
- ✅ Firebase integration for data storage
- ✅ GUI interface for easy monitoring
- ✅ Visual alerts for drowsiness detection
- ✅ Drowsiness and yawn counters

## 🛠️ Technologies Used

- **Python 3.7+**
- **OpenCV** - Computer vision library
- **dlib** - Face detection and landmark prediction
- **Firebase Admin SDK** - Real-time database
- **SciPy** - Distance calculations
- **Tkinter** - GUI framework
- **imutils** - Image processing utilities

## 📦 Installation

### Prerequisites

#### 1. **CMake**
- Download from: https://cmake.org/download/
- Add to PATH: `C:\Program Files\CMake\bin`

#### 2. **Visual Studio C++ Build Tools**
- Download Visual Studio Community Edition
- Install with "Desktop development with C++" workload
- Add to PATH: `C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Tools\MSVC\14.23.28105\bin\Hostx64\x64`

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd DriverDrowsiness
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install --upgrade pip
   pip install cmake
   set CMAKE_GENERATOR=Visual Studio 16 2019 Win64
   pip install dlib
   pip install opencv-python
   pip install scipy
   pip install imutils
   pip install firebase-admin
   pip install python-dotenv
   ```

4. **Set up Firebase credentials**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or select existing one
   - Go to Project Settings → Service Accounts
   - Click "Generate New Private Key"
   - Save the JSON file as `firebase-adminsdk.json` in the project root

5. **Configure environment variables**
   - Copy `.env.example` to `.env`
   - Update with your Firebase credentials:
     ```
     FIREBASE_CREDENTIALS_PATH=firebase-adminsdk.json
     FIREBASE_DATABASE_URL=https://your-project.firebaseio.com/
     ```

## 🚀 Usage

### Run the Application

```bash
python DriverDrowsiness/DrowsinessDetector.py
```

Or use the batch file:
```bash
run.bat
```

### GUI Interface

- Click **"Start Behaviour Monitoring Using Webcam"** button
- The application will start webcam monitoring
- Press **'q'** key to exit

### Monitoring Output

The system displays:
- **Eyes Open/Closed** status
- **Eye Aspect Ratio (EAR)** - Current eye openness
- **Mouth Aspect Ratio (MAR)** - Yawning detection
- **Drowsiness Alerts** - Real-time alerts
- **Yawn Counter** - Total yawns detected

## 📊 Algorithm Details

### Eye Aspect Ratio (EAR)
```
EAR = (||p2 - p6|| + ||p3 - p5||) / (2 * ||p1 - p4||)
```
- **Threshold**: 0.25 (Eyes considered closed below this)
- **Consecutive frames**: 10 (Alert triggered after 10 consecutive closed frames)

### Mouth Aspect Ratio (MAR)
```
MAR = Vertical distance / Horizontal distance
```
- **Threshold**: 0.75 (Yawn detected above this)

## 🔒 Security

**Important:** Never commit sensitive files to version control:
- `firebase-adminsdk.json`
- `.env` file with credentials
- Any API keys or passwords

All sensitive files are listed in `.gitignore`. Always use environment variables for credentials.

## 📁 Project Structure

```
DriverDrowsiness/
├── DrowsinessDetector.py          # Main application
├── SVMclassifier.dat              # Trained SVM model
├── requirement.txt                # Dependencies and setup guide
├── run.bat                         # Windows batch file to run app
├── .gitignore                      # Git ignore rules
├── .env.example                    # Environment variables template
├── README.md                       # This file
├── DriverDrowsiness/              # Additional modules (if any)
└── software/                       # Supporting software/resources
```

## 📈 Performance Metrics

- **Detection Accuracy**: Real-time performance with webcam input
- **Latency**: < 100ms per frame
- **Supported Resolution**: Up to 720p for optimal performance

## 🐛 Troubleshooting

### CMake Installation Issues
- Ensure CMake is added to PATH
- Restart terminal after adding PATH

### dlib Installation Issues
- Make sure Visual Studio Build Tools are properly installed
- Set `CMAKE_GENERATOR` before installing dlib

### Firebase Connection Issues
- Verify `.env` file is properly configured
- Check Firebase project URL
- Ensure service account has database access permissions

### Webcam Issues
- Check if webcam is accessible
- Ensure no other application is using the webcam
- Try different webcam devices if multiple are available

## 📝 Dataset Information

- **Face Detection**: Uses dlib's pre-trained face detector
- **Facial Landmarks**: 68-point facial landmark model
- **SVM Classifier**: Custom trained model (`SVMclassifier.dat`)

## 🔄 Future Enhancements

- [ ] Multi-face detection for multiple users
- [ ] Mobile app integration
- [ ] Cloud-based analytics dashboard
- [ ] ML model improvement with transfer learning
- [ ] Support for different weather conditions
- [ ] Integration with vehicle control systems

## 📄 Documentation

See **[Driver Drowsiness Monitoring System using Visual Behaviour and Machine Learning.docx](./Driver%20Drowsiness%20Monitoring%20System%20using%20Visual%20Behaviour%20and%20Machine%20Learning.docx)** for detailed project documentation.

## 📧 Contact & Support

For issues, questions, or contributions, please feel free to open an issue or contact the development team.

## 📜 License

This project is provided as-is for educational purposes.

## ⚖️ Disclaimer

This system is designed to assist in drowsiness detection and should not be considered as the sole method for preventing road accidents. Always follow traffic safety guidelines and consult professional transportation safety standards.

---

**Last Updated**: February 2026
