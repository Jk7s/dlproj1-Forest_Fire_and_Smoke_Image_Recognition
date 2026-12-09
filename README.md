# M.Tech Deep Learning Project – Fire vs Non-fire Image Classification

- Student registration number: **<YOUR_REG_NO>**
- Dataset: Fire Dataset (Kaggle, `archive_1.zip`) – Project ID: **<YOUR_PROJECT_ID>**
- Class 1 (label 0): `fire`   Class 2 (label 1): `non_fire`
- Kaggle URL: **<YOUR_KAGGLE_URL>**
- Split per class: 8 training + 2 testing images (20 images total)

## Modules (fire_app/modelsdl)
preprocessing, perceptron, mlp, cnn, resnet, efficientnet, convnext, vit, rnn, lstm, gru, transformer, nanogpt
(each model trains for at most 5 epochs on 28x28 grayscale images; nanoGPT is a patch generator, not a classifier).

## Run
Install Python 3.11, then double-click `run.bat`, or:
`.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
`.\.venv\Scripts\python.exe manage.py runserver`
Open http://127.0.0.1:8000/
