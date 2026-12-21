# GLASS-IDENTIFICATION_TEST
AI- PROJECT - GLASS-IDENTIFICATION useing Naive Bayes and Logestic Regression
# Glass Type Identification using Machine Learning

## 📌 Project Overview
This project uses Machine Learning to identify the type of glass based on its chemical composition.
It is a multi-class classification problem.

We built and compared two models:
1. Naive Bayes (GaussianNB)
2. Logistic Regression

**University:** Badr University in Assiut
**School:** Artificial Intelligence and Data Management

## 👥 Team Members
1. Ahmed Badawy - Team Leader
2. Abu Bakr Mohamed
3. Ahmed Hamza
4. Ahmed Gamal Mahmoud
5. Ibrahim Sayed Ibrahim

## 📂 Files in this Repo
- `Glass_Identification.csv` - Dataset
- `بروجكت التيم الغلبان.ipynb` - Full code

## 📊 Dataset
- **Shape:** (214, 10)
- **Features (X):** 9 columns - RI, Na, Mg, Al, Si, K, Ca, Ba, Fe
- **Target (y):** Type_of_glass
- **Missing Values:** 0 - All columns are 214 non-null

### Glass Types Distribution:
- Type 2: 76 samples
- Type 1: 70 samples
- Type 7: 29 samples
- Type 3: 17 samples
- Type 5: 13 samples
- Type 6: 9 samples

## ⚙️ Steps
1. **Step 1:** Import Libraries - pandas, GaussianNB, LogisticRegression, train_test_split, accuracy_score
2. **Step 2:** Load Dataset - `pd.read_csv("Glass_Identification.csv")`
3. **Step 3:** Explore Data - `df.head(6)`, `df.shape`, `df.info()`
4. **Step 4:** Define X & Y - `target = df.columns[-1]`, `X = df.drop(target)`, `y = df[target]`
5. **Step 5:** Train / Test Split - 80% Train (171, 9) / 20% Test (43, 9) - `test_size=0.2`
6. **Step 6:** Build Model 1 - Naive Bayes
7. **Step 7:** Build Model 2 - Logistic Regression

## 📈 Results

| Model | Accuracy |
| :--- | :--- |
| Model 1: Naive Bayes | 55.81% (0.5581) |
| Model 2: Logistic Regression | **67.44% (0.6744)** |

**Best Model:** Logistic Regression

Logistic Regression used `solver='liblinear', max_iter=200, verbose=0`

## ▶️ How to Run
1. Open the `.ipynb` file in Google Colab
2. Upload `Glass_Identification.csv`
3. Run All Cells

## 🛠️ Tools Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- الاستعانة ببعض المساعدة باستخدام meta ai, chat gpt
