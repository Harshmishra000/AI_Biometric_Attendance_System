# AI Biometric Attendance System

An AI-powered attendance management system that uses facial recognition and voice recognition to simplify and automate student attendance tracking.

The application provides separate teacher and student access, subject management, student enrollment, and biometric-based attendance recording.

## Live Demo

Try the application: https://aibiometricattendancesystem-hcgxa3zy8mkcomyumdsovx.streamlit.app/

## Features

- **Teacher Authentication:** Dedicated login for teachers.
- **Student Authentication:** Separate student login and access.
- **Subject Management:** Teachers can create and manage subjects.
- **Student Enrollment:** Students can join subjects using a joining code or shared link.
- **QR Code Generation:** Generates QR codes to simplify student enrollment.
- **Face Recognition:** Uses facial recognition for biometric identity verification.
- **Voice Recognition:** Provides voice-based identity verification.
- **Attendance Tracking:** Records student attendance digitally.
- **Database Integration:** Stores user and attendance information using Supabase.
- **Password Security:** Uses bcrypt for password hashing.

## Tech Stack

**Frontend**
- Python
- Streamlit

**Programming & Computer Vision**
- Python
- OpenCV
- face-recognition
- Pillow

**Face Recognition**
- face-recognition
- OpenCV
- NumPy

**Voice Recognition**
- Resemblyzer
- Librosa

**Database & Authentication**
- Supabase
- bcrypt

**QR Code Generation**
- Segno

**Data Processing**
- Pandas
- NumPy
- scikit-learn

**Deployment**
- Streamlit Community Cloud

## How It Works

1. Teachers and students log in through their respective accounts.
2. Teachers create subjects and share enrollment details with students.
3. Students join subjects using the provided joining code, link, or QR code.
4. Students complete biometric identity verification.
5. The system uses facial or voice recognition for attendance verification.
6. Attendance records are stored in the database for future reference.

## Project Structure

  AI_Biometric_Attendance_System/
    ├── app.py
    ├── requirements.txt
    ├── .streamlit/
    └── README.md

## Installation & Setup

### 1. Clone the Repository

Clone the project from GitHub:

https://github.com/Harshmishra000/AI_Biometric_Attendance_System

### 2. Create a Virtual Environment

  python -m venv venv

Activate the environment on Windows:

  venv\Scripts\activate

### 3. Install Dependencies

  pip install -r requirements.txt

### 4. Configure Environment Variables

Configure the required Supabase credentials and application secrets using Streamlit secrets or environment variables.

Never expose database credentials, API keys, or authentication secrets in public repositories.

### 5. Run the Application

  streamlit run app.py

## Deployment

The application is deployed using Streamlit Community Cloud.

The deployment uses the GitHub repository as its source and `app.py` as the application entry point.

Required secrets and database credentials must be configured securely in the deployment settings.

## Important Notes

- Facial recognition depends on image quality and lighting conditions.
- Voice recognition may be affected by background noise and microphone quality.
- Biometric verification should be performed under suitable conditions.
- Database credentials and authentication secrets must remain private.
- Attendance records depend on successful identity verification and database connectivity.

## Author

**Harsh Mishra**

GitHub: https://github.com/Harshmishra000
