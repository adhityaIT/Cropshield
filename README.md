# CropShield – Full Working Academic Prototype

## Run on Windows 10/11
1. Extract this ZIP.
2. Open the extracted `CropShield_Full_Project` folder.
3. Double-click `run_windows.bat`.
4. Wait for package installation and Flask startup.
5. Open **http://127.0.0.1:5000**.

Manual commands:
```bat
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## Included features
- Farm registration and deletion with SQLite storage.
- Symptom-based crop disease assessment for rice, tomato, potato and cotton.
- Optional crop-leaf photo upload for case documentation.
- Weather/soil risk scoring and recommended field checks.
- Supply consignment records and status updates.
- Alerts and resolve workflow.
- Analytics, assessment history and CSV farm export.
- Demo farms and a sample alert/consignment are added on first launch.

## Honest technical scope
This release does **not** contain a trained image classifier. Uploaded leaf photos are stored as evidence only. Disease suggestions are based on selected symptoms and a small rule-based knowledge base. The environmental risk score is a heuristic indicator, not a trained ML forecast, live weather prediction or yield estimate. Weather values are manually entered. No external market, satellite, sensor, SMS, payment or multi-user authentication integration is active.

For a production-quality research version, the next major milestone is to train and evaluate an image classifier using a properly licensed, representative plant disease dataset, then validate it on field images from the target region. Never apply pesticides based only on this prototype; confirm with a qualified local agricultural extension officer.

## Stack
Python, Flask, Flask-SQLAlchemy, SQLite, HTML, CSS. CPU-only; no GPU required.
