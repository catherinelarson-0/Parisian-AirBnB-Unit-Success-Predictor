# Parisian-AirBnB-Unit-Success-Predictor
This project is a final project for DSC 599: Data Science Senior Capstone, at Creighton University. The desired goal is to create a reliable and accurate model utilizing open-source data from historic AirBnB units in Paris that predicts the monthly revenue of a unit listing, as well as projects its profitability. In completing this project, I hope to assist entrepreneurs in time and fund investment decisions by offering this comprehensively, freely-available risk assessment model.

---
## 📊 Dataset

### Dataset Source: [Link to Dataset](https://www.kaggle.com/datasets/jasonairroi/airbnb-short-term-rental-data-paris/data?select=listings_monthly.csv)

The data was uploaded by Jason_AIRROI. It is publicly available through an [API](https://www.airroi.com/api). The data contains entries from the years 2021-2026, and there are two separate datasets. The most comprehensive dataset contains data describing historical unit offerings for Parisian AirBnB listings. The second dataset contains recent data that is in an easily-accessible and loadable format, with fewer entries. The dataset cannot be uploaded to GitHub due to file size constraints; however, the CSV file is publicly-downloadable through Kaggle.

---
## 💡 File Structure

The [model-code folder](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/tree/main/model-code) contains the code necessary to run each of the models and gain comparable results. Each cell must be run in order and the dataset must be uploaded utilizing Google Colab's file tree. After that, all code should run, so long each cell is run in order!

The Updated_AirBnB_Project-2 file, which is linked [here](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/blob/main/model-code/Updated_AirBnB_Project-2.ipynb), contains the models that consider all listings, whether inactive or active. The Updated_AirBnB_Project_Without_Unavailable_Listings, which is linked [here](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/blob/main/model-code/Updated_AirBnB_Project_Without_Unavailable_Listings.ipynb) contains each of the models from the first file, but also includes models that only consider active listings. Note that the final model deployed is within this file.

The Deployment script contains the code utilized to deploy the model on HuggingFace. It can be found within the [deployment-code directory](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/tree/main/deployment-code).

---

## 🇫🇷 How to Use

Access the HuggingFace link [here](https://huggingface.co/spaces/catherinelarson/paris-airbnb-revenue-predictor), and you will be able to utilize the deployed model. 

ACCURACY DISCLAIMER: This model is a model and cannot replace human judgement. It can produce inaccuracies. Do not use this model as the sole method for risk analysis.

### Running Code Locally

If you would like to run the Colab notebooks and obtain results, you must first clean the data utilizing R. To do so:

1. First, download both datasets from the Kaggle link [here](https://www.kaggle.com/datasets/jasonairroi/airbnb-short-term-rental-data-paris/data?select=listings_monthly.csv). Ensure that you download the CSV file format! The only two files to download are `listings_monthly.csv` and `past_rates.csv`
2. Next, download both notebook files within the model-code folder, linked [here](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/tree/main/model-code).
3. Next, upload the datasets to your R environment, as named.
4. Next, download the ParisianAirBnB.qmd file, linked [here](https://github.com/catherinelarson-0/Parisian-AirBnB-Unit-Success-Predictor/blob/main/dataset-cleaning-and-join/ParisianAirBnB.qmd).
5. Create a safe directory on your computer for the project, and ensure it is in a location that is easy to find.
6. Change "your-file-path-to-listings-monthly" in line 26 to the file path to your project directory. It will end with "/listings_monthly.csv"
7. Change "your-file-path-to-past-rates" in Line 36 to the file path to your project directory. It will end with "/monthly_paris.csv"
8. Run all cells within the R script.
9. Export the newly-joined dataset by running the following commands in the R terminal:
   
```
library(readr)
write_csv(new_paris, "new_paris.csv")
```
After exporting the newly-joined dataset:

1. Upload the notebooks to Google Colab by visiting the [website](https://colab.research.google.com) and click "Upload Notebook." Select the desired notebook from your local Downloads folder.
2. Next, within your runtime session, upload the `new_paris.csv` file to Google Colab's folder structure. Both notebooks are compatible with this file. You will need to upload the dataset each time a new runtime session begins.
3. Run the code in Google Colab in order!

---

## 👩‍💻 Team Members

This project was developed as a part of the DSC 599 - Data Science Senior Capstone course. Catherine Larson is the sole contributor.

| Name | GitHub |
|------|--------|
| [Catherine Larson] | [@catherinelarson-0](https://github.com/catherinelarson-0) |

---

## 🔍 References

1. Adams, A. (2026, July 13). How Many Tourists Visit Paris Each Year? [Paris Tourism Statistics] - Top Paris Hotels. https://topparishotels.com/paris-tourism-statistics/

2. Alharbi, Z. H. (2023). A Sustainable Price Prediction Model for Airbnb Listings Using Machine Learning and Sentiment Analysis. <I>Sustainability</i>, 15(17), 13159. https://doi.org/10.3390/su151713159

3. Fernandez, J. R., Cahigas, M. M. L., & Bautista, J. V. (2026). Analyzing guests’ preferences for Airbnb bookings in Japan using machine learning algorithms. <i>Acta Psychologica</i>, 266. https://doi.org/10.1016/j.actpsy.2026.106919

4. Li, X., Liao, J., & Gao, T. (2022). Airbnb (Air Bed and Breakfast) Listing Analysis Through Machine Learning Techniques. In R. S. Segall, & Niu, G. (Eds.), Biomedical and Business Applications Using Artificial Neural Networks and Machine Learning (pp, 209-229). IGI Global. https://research.ebsco.com/c/6w3ghh/search/details/7eu2evriaf?request-context=plink&db=e000xna.

5. JasonAirROI. (2026). AirBnB Data: Paris 5-Year. Dataset. Kaggle. https://www.kaggle.com/datasets/jasonairroi/airbnb-short-term-rental-data-paris/data?select=listings_monthly.csv

6. Maggitas, C. (2026, July 9). <i>The World’s Most-Visited Cities</i>. U. S. News & World Report. https://travel.usnews.com/gallery/worlds-most-visited-cities?slide=3

7. Panahandeh, A., Rabiei-Dastjerdi, H., Goktas, P., & McArdle, G. (2025). Answering new urban questions: Using eXplainable AI-driven analysis to identify determinants of Airbnb price in Dublin. <i>Expert Systems with Applications</i>, 260. https://doi.org/10.1016/j.eswa.2024.125360

8. Rezazadeh Kalehbasti, P., Nikolenko, L., & Rezaei, H. (2021). Airbnb Price Prediction Using Machine Learning and Sentiment Analysis. In A. Holzinger, P. Kieseberg, A. M. Tjoa, & E. Weippl (Eds.), <i>Machine Learning and Knowledge Extraction</i> (Vol. 12844, pp. 173–184). Springer International Publishing. https://doi.org/10.1007/978-3-030-84060-0_11

9. Spain Population (2026). Worldometer. Retrieved September 21, 2026, from https://www.worldometers.info/world-population/spain-population/
