# Glaucoma Visual Field Prediction — Full Stack App

AI-powered web application that predicts a patient's Visual Field (VF)
from a fundus photograph and clinical data using a Conditional Diffusion
Probabilistic Model (CDPM).

---

## Quick Start

### 1. Place your model checkpoint

Copy `best_model.pt` into the `checkpoints/` folder:

```
checkpoints/
└── best_model.pt      ← your trained model
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> Requires Python 3.9+. GPU (CUDA) is optional — CPU works too.

### 3. Run the server

```bash
python app.py
```

### 4. Open in browser

```
http://localhost:5000
```

---

## Project Structure

```
glaucoma-prediction/
├── app.py              ← Flask server (routes + API)
├── inference.py        ← Model architecture + inference logic
├── requirements.txt
├── checkpoints/
│   └── best_model.pt   ← PUT YOUR MODEL HERE
├── uploads/            ← Auto-created, temp image storage
├── static/
│   ├── css/style.css
│   └── js/app.js
└── templates/
    ├── index.html      ← Landing page
    ├── form.html       ← Patient details form
    └── result.html     ← VF prediction result
```

---

## Inputs

| Field          | Required | Description                    |
|----------------|----------|-------------------------------|
| Fundus Image   | Yes      | Retinal photograph (JPG/PNG)  |
| Gender         | No       | Male / Female                  |
| Patient Age    | No       | Years                          |
| IOP            | No       | Intraocular Pressure (mmHg)   |
| CCT            | No       | Central Corneal Thickness (μm)|

Missing clinical fields use the model's learned null tokens.

## Output

- 61-point Visual Field map in the Humphrey 24-2 layout
- Colour-coded sensitivity heatmap (0–35 dB)
- Mean sensitivity, min/max, and count of low-sensitivity points
- Downloadable CSV with all 61 predicted values

---

## Notes

- First run downloads the ViT-B/16 pretrained weights (~330 MB).
- Inference takes ~15–45 s on CPU, ~5 s on GPU (100 diffusion steps).
- For production deployment, use `gunicorn app:app`.
