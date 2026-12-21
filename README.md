# 🔥 Flame Workshop

### Compare machine learning and deep learning for a simple temperature conversion

![Flask](https://img.shields.io/badge/Flask-111827?style=for-the-badge&logo=flask&logoColor=white) ![ML](https://img.shields.io/badge/ML-FF6B35?style=for-the-badge) ![Deep learning](https://img.shields.io/badge/Deep_Learning-7C3AED?style=for-the-badge)

[Overview](#overview) · [Features](#features) · [How it works](#how-it-works) · [Run locally](#run-locally)

## Overview

Flame Workshop is a small Flask web app that takes a temperature in Fahrenheit and predicts its Celsius value with one of two trained models. It is an educational project for exploring how a browser interface, a Flask API, and saved models work together.

## Features

- Enter a Fahrenheit temperature in the browser.
- Choose between a Linear Regression model and a Deep Learning model.
- View the selected model, Fahrenheit input, and Celsius prediction.
- Send predictions through the Flask **/predict** JSON endpoint.

## How it works

1. Choose a temperature and model in the page.
2. The browser sends the input to Flask at **/predict**.
3. Flask runs the selected saved model and returns a JSON result.
4. The page displays the input, model name, and predicted Celsius value.

<details>
<summary>Project structure</summary>

- app.py — Flask page and prediction endpoint.
- templates/index.html — temperature input, model selector, and result display.
- models/f_model.joblib — saved Linear Regression model.
- models/dl_model.keras — saved TensorFlow model.
- train_models.py — model training script.
- requirements.txt — Python dependencies.

</details>

<details>
<summary>Run it on your computer</summary>

You need Python installed.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

</details>

## Built with

Python · Flask · NumPy · Joblib · TensorFlow · HTML · JavaScript

---

Made as a hands-on machine learning and web development project.
