# Drowsiness Detection System - Setup and Run Guide

## Overview
This is an AI-powered drowsiness detection system that uses MobileNetV2 deep learning model to monitor eye closure and alert users to prevent accidents caused by fatigue.

## Prerequisites
- Python 3.8 or higher
- Webcam/Camera
- Internet connection (for downloading dependencies)

## Step-by-Step Setup Instructions

### 1. Environment Setup

#### Option A: Automatic Setup (Recommended)
```bash
# Clone or navigate to the project directory
cd "Drowsiness-Detection-MobilenetV2_model-main"

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

#### Option B: Manual Setup
```bash
# Install core packages individually
pip install tensorflow>=2.16.0
pip install opencv-python>=4.8.0
pip install flask>=2.3.0
pip install numpy>=1.24.0
pip install matplotlib>=3.7.0
pip install scikit-learn>=1.3.0
pip install pillow>=10.0.0
```

### 2. Verify Installation

#### Test Model Loading
```bash
python predict.py
```
Expected output:
```
Model Prediction Done.
Is Alert.
```

#### Check Model File
```bash
dir *.keras
```
You should see:
```
drowsiness_mobilenetv2.keras
```

### 3. Run the Web Application

#### Start the Flask Server
```bash
python app.py
```

Expected output:
```
* Serving Flask app 'app'
* Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment.
* Running on http://127.0.0.1:5000
Press CTRL+C to quit
```

#### Access the Web Interface
1. Open your web browser
2. Navigate to: `http://127.0.0.1:5000`
3. You should see a beautifully styled web interface with:
   - DrowsyGuard branding
   - Live video feed area
   - Control panel
   - Real-time detection status

### 4. Using the Drowsiness Detection System

#### Start Detection
1. Click the **"Start Detection"** button
2. Allow camera permissions when prompted
3. The system will:
   - Initialize your webcam
   - Start real-time video processing
   - Monitor for drowsiness indicators
   - Display detection status

#### Monitor Status
- **Green indicator**: System active, user alert
- **Red indicator**: Drowsiness detected, alarm active
- **Processing status**: Shows if AI model is analyzing frames

#### Stop Detection
1. Click **"Stop Detection"** button
2. Video feed will stop
3. Alarm will be silenced
4. System returns to ready state

### 5. Features Available

#### Web Interface Features
- **Real-time video monitoring** with overlay indicators
- **Live status updates** showing detection state
- **Automatic alarm system** with audio alerts
- **Dark/Light theme toggle** (click moon/sun icon)
- **Responsive design** works on desktop and mobile
- **Alert history** tracking recent drowsiness events

#### AI Model Features
- **MobileNetV2 architecture** for high accuracy
- **99.2% accuracy** rate
- **< 1 second response time**
- **Real-time processing** at 30 FPS

### 6. Troubleshooting

#### Common Issues

**Issue: CSS not loading / Unstyled interface**
```bash
# Verify CSS file exists
dir static\style.css

# If missing, recreate the CSS file (see style.css content)
```

**Issue: Camera not working**
```bash
# Check camera permissions in browser
# Ensure no other app is using the camera
# Try restarting the browser
```

**Issue: Model loading errors**
```bash
# Verify model file exists
dir *.keras

# Reinstall TensorFlow if needed
pip uninstall tensorflow
pip install tensorflow>=2.16.0
```

**Issue: Port already in use**
```bash
# Kill existing Flask process or use different port
python app.py --port 5001
```

#### Error Messages and Solutions

**"Could not open webcam"**
- Check camera connection
- Verify browser camera permissions
- Close other applications using camera

**"TensorFlow GPU support not available"**
- This is normal and doesn't affect functionality
- System will use CPU for processing

**"404 Not Found" for CSS files**
- Ensure static folder contains style.css
- Restart Flask server after adding CSS file

### 7. Project Structure

```
Drowsiness-Detection-MobilenetV2_model-main/
|
|-- app.py                 # Main Flask web application
|-- driver.py              # Model training script
|-- predict.py             # Model testing script
|-- requirements.txt       # Python dependencies
|-- .env                   # Environment variables
|-- drowsiness_mobilenetv2.keras  # Trained AI model
|-- static/
|   |-- style.css          # Web interface styling
|   |-- alarm.mp3          # Alert sound file
|-- templates/
|   |-- index.html         # Web interface template
|-- venv/                  # Virtual environment
```

### 8. Advanced Usage

#### Training Your Own Model
```bash
# Prepare dataset in "mrl and drowsy dataset combine/train/"
# Run training script
python driver.py
```

#### Customization Options
- Modify detection threshold in `app.py` (line 39: `if prediction[0][0] > 0.5`)
- Change alarm sound by replacing `static/alarm.mp3`
- Adjust UI colors by editing `static/style.css`

### 9. Performance Tips

#### Optimize for Better Performance
- Use good lighting conditions
- Position camera at eye level
- Ensure stable internet connection for web interface
- Close unnecessary background applications

#### System Requirements
- **Minimum**: 4GB RAM, dual-core CPU
- **Recommended**: 8GB RAM, quad-core CPU
- **Storage**: 100MB free space

### 10. Safety and Privacy

#### Privacy Considerations
- Video processing happens locally on your machine
- No data is sent to external servers
- Camera feed is not recorded or stored

#### Safety Guidelines
- This system is designed as an assistive tool
- Always prioritize safe driving practices
- Take regular breaks even if system shows no drowsiness

## Quick Start Summary

1. **Setup**: `python -m venv venv && venv\Scripts\activate && pip install -r requirements.txt`
2. **Test**: `python predict.py`
3. **Run**: `python app.py`
4. **Access**: Open `http://127.0.0.1:5000` in browser
5. **Use**: Click "Start Detection" to begin monitoring

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Verify all files are present in project directory
3. Ensure Python and dependencies are properly installed
4. Test camera functionality with other applications

---

**Note**: This system is for demonstration and educational purposes. Always follow local traffic laws and drive safely.
