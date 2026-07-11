Breast Cancer Prediction and Prevention

An EPICS project that uses deep learning to predict breast cancer risk from imaging data, built to be accessible for community-level healthcare and to encourage early detection and prevention.

The application lets a user create an account, upload a scan image, and receive a risk assessment (Low / Moderate / High probability) along with tailored, easy-to-understand next-step recommendations. Past scans are saved to the user's account so they can revisit their history and reports over time.

Features


User authentication — sign up, log in, and log out with securely hashed passwords (Flask-Login + Werkzeug).
Image-based risk analyzer — upload a scan image and get a prediction powered by a fine-tuned EfficientNetB3 model.
Risk classification & guidance — results are grouped into Low, Moderate, and High risk bands, each paired with specific, actionable recommendations (e.g. routine screening vs. diagnostic imaging vs. specialist referral).
Scan history — every analysis is saved to the database and linked to the logged-in user for later reference.
Prevention & symptoms resources — dedicated pages with educational content to support early detection and preventive care.
Simple web dashboard — landing page, dashboard, analyzer, and report views built with Flask templates.


Project Structure

Breast-cancer-prediction-and-prevention/
├── backend.py            # Flask app: routes, auth, DB models, prediction logic
├── imagenet_model.h5     # Pretrained/fine-tuned model weights
├── templates/             # HTML templates (landing, login, signup, analyzer, result, etc.)
├── static/                # CSS and static assets
└── .github/workflows/     # CI configuration


Usage

Navigate to http://localhost:8000 and sign up for an account.
Log in and go to the dashboard.
Open the Analyzer, upload a scan image, and submit.
View your risk result and recommendation.
Check the History page anytime to review past reports, or visit Prevention and Symptoms for educational resources.
