🅿️ Smart Parking Space Detection using OpenCV

This project detects available parking spaces in a parking lot using Computer Vision.
It processes a parking lot video, identifies empty and occupied spots, and displays real-time availability.

🚀 Features

Manual parking space selection using mouse clicks.

Real-time detection of empty vs. occupied spaces.

Adjustable thresholds with OpenCV trackbars for tuning.

Displays:

Parking spots with green (free) or red (occupied) boxes.

Live counter of available spots.

📂 Project Structure
SmartParking/
│── ParkingSpacePicker.py   # Select and save parking space coordinates
│── main.py                 # Main detection script (with/without trackbars)
│── withCarPos.py           # Detection using polygons + trackbars
│── carPark.mp4             # Sample parking lot video
│── carParkImg.png          # Static image for picking spots
│── CarParkPos              # Pickled file storing positions
│── polygons                # Pickled file storing polygon points
│── README.md               # Project documentation

⚙️ Installation

Clone the repository and install dependencies:

git clone https://github.com/Mosensei7/SmartParking.git
cd SmartParking
pip install -r requirements.txt

requirements.txt
opencv-python
cvzone
numpy

▶️ Usage
1. Select Parking Spaces

Run:

python ParkingSpacePicker.py


Left Click → add a new parking spot

Right Click → remove a spot

Saves spots into CarParkPos file.

2. Run Parking Detection
python main.py


Shows the parking lot video.

Each spot is marked green if free and red if occupied.

A counter shows total available spaces.

3. Run with Trackbars (Fine-Tuning)
python withCarPos.py


Use trackbars (Val1, Val2, Val3) to adjust detection thresholds.

📊 Output

Green boxes → free spaces

Red boxes → occupied spaces

Free count displayed at the top

Example (screenshot):


🛠️ How It Works

Manually define parking regions using ParkingSpacePicker.py.

Convert video frames to grayscale, blur, and threshold.

Apply contour and pixel count analysis inside each defined region.

If pixel count < threshold → spot is free, else occupied.

✨ Future Improvements

Use deep learning (YOLO, Mask R-CNN) for more robust detection.

Support real-time CCTV feed instead of pre-recorded video.

Web dashboard for monitoring multiple lots.

📜 License

This project is licensed under the MIT License.

🔗 Author: Mohsen Ibrahim
