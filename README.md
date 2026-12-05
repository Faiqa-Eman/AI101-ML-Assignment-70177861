# AI101 ML Assignment

| | |
|---|---|
| Name | FAIQA EMAN |
| Roll No | 70177861 |
| Section | A |

## Graded tasks
- Pool A: A1 Breast Cancer Diagnosis
- Pool B: B3 Clothing Reviews
- Pool C: C3 Image Captioning

## Task A1
- Notebook: A1_Breast_Cancer/A1_notebook.ipynb
- Report: A1_Breast_Cancer/report/ (baad mein)
## Task B3
- Notebook: B3_Clothing_Reviews/B3_notebook.ipynb
- Report: B3_Clothing_Reviews/report/70177861_B3_Report.pdf
## Task C3
-C3_Image_Captioning/C3_notebook.ipynb
-C3_Image_Captioning/report/70177861_C3_Report.pdf
## How to run Task A1
1. `pip install -r requirements.txt`
2. Open the notebook and choose Run All.
The dataset is downloaded automatically (see A1_Breast_Cancer/data/README.md).
## How to run Task B3
1.pip install -r requirements.txt
2.Open the notebook and choose Run All.
A1 downloads its dataset automatically. For B3, download the CSV from Kaggle and put it next to the notebook (see B3_Clothing_Reviews/data/README.md).
## How to run Task C3
1. Open C3_notebook.ipynb in Google Colab.
2. Choose Runtime, Change runtime type, T4 GPU.
3. Create a Kaggle API key (Kaggle Settings) and put your username and key
   in the first cell (KAGGLE_USERNAME and KAGGLE_KEY). Do not share the key.
4. Choose Runtime, Run all. The notebook downloads Flickr8k with kagglehub,
   extracts ResNet50 and EfficientNet-B0 features, trains both models and
   prints the BLEU scores.
5. Seed 42. Total run time is a few minutes on a T4 GPU.
