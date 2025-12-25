## Run on Windows

- **Prerequisites:** Python 3.9–3.12 installed; a working webcam; optionally a `background.png` image in the project root.

- **Setup:**
	1. Open PowerShell in the project folder: `c:\Users\Hp\Downloads\Attendance`.
	2. Create and activate a virtual environment:
		 - Create: `python -m venv .venv`
		 - Activate: `.\.venv\Scripts\Activate.ps1`
	3. Install dependencies: `pip install -r requirements.txt`

- **Run the app:**
	- Start the Flask server: `python app.py`
	- Open the app in your browser: `http://127.0.0.1:5000/`

- **Using the app:**
	- "Add New User" to capture face images and train the model.
	- "Take Attendance" opens the webcam and logs recognized faces to the daily CSV in the `Attendance/` folder.

- **Notes & Troubleshooting:**
	- "manage.py runserver" is for Django; this project is Flask—use `python app.py` instead.
	- If `background.png` is missing, the app falls back to a plain background.
	- Allow camera permissions if prompted. If OpenCV fails to open the webcam, verify `opencv-python` is installed and that no other app is using the camera. If you still see "Could not read frames from the webcam", unplug/replug the camera or choose a different camera index in code (e.g., `cv2.VideoCapture(1)`).

# face_recognition_flask