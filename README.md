GlimpseTech — Developer Assignment  
                      by Ankit Thepe

Overview
This project implements a real-time camera zoom application designed for assistive vision use cases. The app provides a fullscreen camera preview with zoom functionality from 1x to 10x while maintaining stable real-time performance (~30 FPS).

Approach
Digital zoom inherently introduces blur due to pixel interpolation. Instead of attempting unrealistic reconstruction of lost details, the focus was on improving perceptual sharpness using lightweight and hardware-accelerated techniques.

Zoom was implemented using the Camera2 API via SCALER_CROP_REGION, enabling smooth and efficient digital zoom. To enhance clarity at higher zoom levels, edge enhancement, noise reduction, and adaptive exposure control were applied. Additionally, a text enhancement mode was introduced using monochrome conversion and contrast boosting to improve readability in text-heavy scenes.

Initially, convolution-based sharpening was explored, but it significantly reduced performance. Therefore, the final solution relies on hardware-supported image processing to ensure real-time responsiveness.

Features
- Smooth zoom from 1x to 10x
- Real-time camera preview (≥30 FPS)
- Zoom level display and FPS counter
- Text enhancement mode for improved readability
- Center bounding box for optimal viewing alignment

Performance
The application maintains approximately 30 FPS (29–31 FPS) across all zoom levels, ensuring smooth interaction without latency.

Key Insight
Due to the limitations of digital zoom, no new image details can be created. The solution focuses on enhancing perceived clarity while maintaining real-time performance.

Result
The system demonstrates improved readability at higher zoom levels, particularly for text, while preserving stability and responsiveness.