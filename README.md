# ESP32-CAM Smart Glass with Integrated OCR and TTS

This project provides a complete smart glass solution using ESP32-CAM that captures images, extracts text using OCR, generates TTS audio, and plays it back through a speaker.

## 🚀 Complete Smart Glass System

**End-to-end solution: Image → Text → Audio → Speaker**

- ✅ **ESP32-CAM** captures images with button press
- ✅ **Server** processes OCR and generates TTS audio automatically
- ✅ **ESP32** downloads and plays audio through I2S speaker
- ✅ **Real-time** processing with status feedback

## 🎵 Audio Features

- **I2S Audio Output**: High-quality digital audio via I2S interface
- **Automatic Audio Download**: ESP32 automatically fetches generated audio
- **Audio Feedback**: Success/error tones for system status
- **Speaker Integration**: Direct connection to speakers or amplifiers
- **Real-time Playback**: Streams audio directly from server

## System Architecture

```
ESP32-CAM → Server → OCR → TTS → Audio File → ESP32 → Speaker
    ↓         ↓       ↓     ↓        ↓         ↓       ↓
  Button   Upload   Text  Audio   Download   I2S    Audio
  Press    Image   Extract Generate  File    Play   Output
```

## Features

- **Integrated Processing**: OCR and TTS in single pipeline
- **Automatic Audio Generation**: No separate scripts needed
- **Real-time Status Tracking**: Monitor both OCR and TTS progress
- **ESP32 Audio Integration**: Direct audio playback capability
- **File Verification**: Check if files exist before serving
- **Comprehensive Error Handling**: Graceful handling of failures
- **Asynchronous Processing**: Non-blocking operations

## Installation

### Server Setup
1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Install Tesseract OCR:
   - Windows: Download from https://github.com/UB-Mannheim/tesseract/wiki
   - Linux: `sudo apt-get install tesseract-ocr`
   - macOS: `brew install tesseract`

### ESP32 Hardware Setup
1. **I2S DAC Module**: MAX98357A or similar
2. **Speaker**: 8Ω, 3-5W
3. **Wiring**: Follow `ESP32_Audio_Wiring_Guide.md`

## Usage

### Start the Server
```bash
python main.py
```

The server will start on `http://0.0.0.0:8000`

### Upload ESP32 Code
1. Upload `ESP32_Audio_Simple.ino` to your ESP32-CAM
2. Connect audio components following the wiring guide
3. Press button to capture image and hear audio

### API Endpoints

#### New Integrated Endpoints
- `POST /upload` - Upload image (triggers OCR + TTS automatically)
- `GET /processing-results` - Get all results with OCR and TTS status
- `GET /processing-result/{filename}` - Get complete result for specific file
- `GET /audio/{filename}` - Download audio file
- `GET /text/{filename}` - Get extracted text only

#### Legacy Endpoints (for backward compatibility)
- `GET /ocr-result/{filename}` - Get OCR result (redirects to processing-result)
- `GET /ocr-results` - Get all OCR results (redirects to processing-results)
- `GET /tts/{filename}` - Download TTS audio (redirects to audio)

### Test Scripts

- `python test_audio_system.py` - Test ESP32 audio system
- `python test_tts.py` - Legacy TTS testing (still works)

## How the Complete System Works

### 1. Image Capture (ESP32-CAM)
```
Button Press → Camera Capture → Image Upload to Server
```

### 2. Server Processing
```
Image Upload → OCR Processing → TTS Generation → Audio File Ready
```

### 3. Audio Playback (ESP32-CAM)
```
Check for Audio → Download Audio → I2S Playback → Speaker Output
```

### 4. Status Feedback
```
Real-time updates for both OCR and TTS progress
```

## Processing Status Types

- **`processing`** - Initial upload, processing started
- **`ocr_completed`** - Text extracted, audio generation starting
- **`completed`** - Both OCR and TTS finished successfully
- **`ocr_only`** - OCR completed but TTS failed/skipped
- **`error`** - Processing failed

## Audio Status Types

- **`pending`** - Waiting for OCR to complete
- **`generating`** - Audio generation in progress
- **`completed`** - Audio file created successfully
- **`failed`** - Audio generation failed
- **`skipped`** - No valid text for audio generation

## ESP32 Audio Configuration

### I2S Pin Connections
| ESP32 Pin | I2S DAC Pin | Description |
|-----------|-------------|-------------|
| GPIO 14   | BCK         | Bit Clock |
| GPIO 15   | WS/LRCK     | Word Select |
| GPIO 2    | DIN         | Data Input |
| 3.3V      | VIN         | Power |
| GND       | GND         | Ground |

### Audio Feedback Tones
- **Startup**: 800Hz for 0.5s
- **Upload Success**: 1000Hz for 0.25s
- **Audio Found**: 1200Hz for 0.125s
- **Error**: 400Hz for 0.375s

## Example Workflow

1. **ESP32 button press** → Camera captures image
2. **Image uploads** to server via HTTP POST
3. **Server processes** OCR and generates TTS audio
4. **ESP32 checks** for completed audio files
5. **Audio downloads** and plays through I2S speaker
6. **Status feedback** via LED and tones

## File Structure

```
final/
├── main.py                     # Integrated FastAPI server
├── ESP32_Audio_Simple.ino      # ESP32 code with audio
├── ESP32_Audio_Wiring_Guide.md # Hardware wiring guide
├── test_audio_system.py        # Audio system testing
├── requirements.txt            # Python dependencies
├── uploaded_images/            # Uploaded images
├── output_audio/               # Generated TTS audio files
└── README.md                   # This file
```

## Benefits of Complete System

- **End-to-End Solution**: Complete smart glass functionality
- **Automatic Processing**: No manual intervention needed
- **Real-time Audio**: Immediate audio feedback
- **Hardware Integration**: Direct speaker connection
- **Status Feedback**: Visual and audio status indicators
- **Scalable**: Easy to extend with additional features

## Troubleshooting

### Server Issues
- Make sure Tesseract is installed and in PATH
- Check that all Python dependencies are installed
- Verify server is running on correct IP address
- Check console output for detailed processing status

### ESP32 Audio Issues
- Verify I2S wiring connections
- Check speaker impedance (8Ω recommended)
- Test with startup tone function
- Ensure proper power supply
- Check WiFi connectivity

### Audio Quality Issues
- Use external amplifier for better volume
- Adjust I2S gain settings
- Check speaker quality and wattage
- Verify audio file generation on server

## Hardware Requirements

### ESP32-CAM
- ESP32-CAM module
- Button for triggering
- I2S DAC module (MAX98357A recommended)
- Speaker (8Ω, 3-5W)
- Jumper wires

### Server
- Python 3.7+
- FastAPI server
- Tesseract OCR
- Internet connection (for gTTS)