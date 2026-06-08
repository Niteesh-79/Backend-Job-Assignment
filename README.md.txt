# Number Plate Detection System (ALPR)

### Technical Framework Walkthrough
This solution utilizes a modern 2-stage vision pipeline tailored for high-speed industrial processing:
1. **Object Detection Engine (YOLOv8):** Used to isolate vehicles (cars, trucks, buses) within noisy surveillance feeds. YOLOv8 naturally supports multi-frame processing, multiple instances per frame, and remains resilient against poor lighting conditions.
2. **Optical Character Recognition Engine (EasyOCR):** Leverages deep learning text-line localization to read text inside the target crops.

### Resolving Challenging Edge Cases:
- **Angled & Tilted Plates:** EasyOCR is natively built using a text-localization network (CRAFT) which handles skewed character orientations much better than traditional Tesseract OCR configurations.
- **Occlusion & Low Lighting:** The tracking layer crops directly down to the vehicle's specific zone, narrowing down noise. High-confidence validation logic strings out bad frames.
- **Multiple Plates per Frame:** The script dynamically runs detections in a non-blocking loop per detected bounding box array, allowing multi-car extraction simultaneously.

### Steps to Run
1. Ensure dependencies are satisfied: `pip install ultralytics easyocr opencv-python-headless`
2. Run the script: `python script.py`