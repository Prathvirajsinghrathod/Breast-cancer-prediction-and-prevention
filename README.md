# Breast Cancer Prediction and Prevention
 
An EPICS project that uses deep learning to predict breast cancer risk from imaging data, built to be accessible for community-level healthcare and to encourage early detection and prevention.
 
The application lets a user create an account, upload a scan image, and receive a risk assessment (Low / Moderate / High probability) along with tailored, easy-to-understand next-step recommendations. Past scans are saved to the user's account so they can revisit their history and reports over time.
 
## Features
 
- **User authentication** — sign up, log in, and log out with securely hashed passwords (Flask-Login + Werkzeug).
- **Image-based risk analyzer** — upload a scan image and get a prediction powered by a fine-tuned EfficientNetB3 model.
- **Risk classification & guidance** — results are grouped into Low, Moderate, and High risk bands, each paired with specific, actionable recommendations (e.g. routine screening vs. diagnostic imaging vs. specialist referral).
- **Scan history** — every analysis is saved to the database and linked to the logged-in user for later reference.
- **Prevention & symptoms resources** — dedicated pages with educational content to support early detection and preventive care.
- **Simple web dashboard** — landing page, dashboard, analyzer, and report views built with Flask templates.

## Tech Stack
 
| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Machine Learning | TensorFlow / Keras, EfficientNetB3 (transfer learning) |
| Database | SQLAlchemy (Flask-SQLAlchemy) |
| Auth | Flask-Login, Werkzeug security |
| Frontend | HTML, CSS (Jinja2 templates) |
 
## Project Structure
 
```
Breast-cancer-prediction-and-prevention/
├── backend.py            # Flask app: routes, auth, DB models, prediction logic
├── imagenet_model.h5     # Pretrained/fine-tuned model weights
├── templates/             # HTML templates (landing, login, signup, analyzer, result, etc.)
├── static/                # CSS and static assets
└── .github/workflows/     # CI configuration
```

## How It Works
 
1. A user signs up / logs in.
2. From the dashboard, they upload a breast scan image on the **Analyzer** page.
3. The image is preprocessed and passed through an EfficientNetB3-based model (with data augmentation layers used during training) to produce a probability score.
4. The score is mapped to a risk band:
   - **< 30%** → Low probability
   - **30%–50%** → Moderate concern
   - **> 50%** → High probability
5. A recommendation tailored to that risk band is generated and shown to the user, and the result is saved to their scan history.

### Installation
 
```bash
git clone https://github.com/Prathvirajsinghrathod/Breast-cancer-prediction-and-prevention.git
cd Breast-cancer-prediction-and-prevention
pip install flask flask_sqlalchemy flask_login tensorflow numpy werkzeug
```
 
### Running the app
 
```bash
python backend.py
```
