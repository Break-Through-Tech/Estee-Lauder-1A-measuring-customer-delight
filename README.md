# AI Studio Challenge Project Title - Estee Lauder 1A: Measuring Customer Delights

> 💡 **Note for the team:** This is just a template. Update the above title with your AI Studio Challenge Project name. Remove all guidance notes and example text in this template and populate this README with your own content. You can work on this README throughout AI Studio, and get feedback from your AI Studio Coach and Challenge Advisor before finalizing it.  

---

### 👥 **Team Members**

**Example:**

| Name             | GitHub Handle | Contribution                                                             |
|------------------|---------------|--------------------------------------------------------------------------|
| Ronjan Mian      | @ronjanhusainmian| Data exploration, visualization, Data collection, exploratory data analysis (EDA), Data preprocessing, feature engineering, data validation, Model selection, model training and optimization, Model evaluation, performance analysis, results interpretation         |
| Michelle Mendez  | @jramirez     |  Data exploration, visualization, Data collection, exploratory data analysis (EDA), Data preprocessing, feature engineering, data validation, Model selection, model training and optimization, Model evaluation, performance analysis, results interpretation |
| Bailey Perillo   | @baileyperillo|  Data exploration, visualization, Data collection, exploratory data analysis (EDA), Data preprocessing, feature engineering, data validation, Model selection, model training and optimization, Model evaluation, performance analysis, results interpretation, overall project coordination               |
| Luis Saldana (CA)| @les67        |  Teaching lectures, introducing milestones, critiquing insights and presentations |
| Pradumna Gautam (Coach)|         |  Overseeing overall project progress, supporting in technical or teamwork issues          |


 overall project coordination,  dataset documentation,



---

## 🎯 **Project Highlights**

**Example:**

- Developed a machine learning model using `[model type/technique]` to address `[challenge project task]`.
- Achieved `[key metric or result]`, demonstrating `[value or impact]` for `[host company]`.
- Generated actionable insights to inform business decisions at `[host company or stakeholders]`.
- Implemented `[specific methodology]` to address industry constraints or expectations.


**Hightlights:**
- Developed a machine learning model using OLS regression to address whether the digital fragrance feature cause an increase of revenue per session (RPS) or did other factors at the same time increased the sales.
- Achieved a certain result, demonstrating our techical process, evidence, certainty for Estee Lauder.
- Generated actionable insights to inform business decisions at Estee Lauder.
- Translate our technical insights into meaningful business impact for Estee Lauder.
- Learned Affected Treatment Effect on the Treated, Difference in Differences, causal inference, and other methods used in a business and technical setting.
  
---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

* How to clone the repository
* How to install dependencies
* How to set up the environment
* How to access the dataset(s)
* How to run the notebook or scripts


**How to run the notebook or scripts** *(preferred to cloning repository)*


**1. Open the Google Colab Jupyter Notebook.**
   * If you are using the Jupyter Notebook used for this project, skip to step 3.

     
**2. Import the dependencies.**
 Do this by hovering body of the page and opening a coding box. These are the ones used for this project:
   ```
import os
import pandas as pd
import numpy as np
import statsmodels.api as sm
import matplotlib.pyplot as plt
import seaborn as sns

   ```
**3. Import dataset.**
   Download the market_week_data.csv from the github repository and upload it into your google Drive.
 Mount Google Drive.
 Run the following code in a code cell to connect Google Drive to Google Colab:
 ```
from google.colab import drive
drive.mount('/content/drive')

 ```
Follow the prompts to authorize access to your Google Drive account.

Locate the CSV File
- Click the folder icon on the left sidebar of Google Colab.
- Navigate to drive → MyDrive.
- Locate market_week_data.csv.
- Right-click the file and select Copy path.

**4. Load the Dataset**

Use Pandas to read the CSV file into a DataFrame:
 ```
 df = pd.read_csv('/content/drive/MyDrive/market_week_data.csv')
 ```
Replace the file path with the copied path if the dataset is stored in a different folder.

**Verify the Dataset**
Run the following code to display the first five rows and confirm that the dataset was successfully loaded:
```
df.head()
```


**How to clone the repository**


1. On the github repository, click on the green button labeled "Code" above the files list and right of the "add file" button. From there should be a drop down menu, in which you could choose your way of cloning. The preferred way is to use the URL link.
2. In your remote repository, go to the terminal, and find a appropriate place to find the repository.
3. In the terminal, use the command:
```
 git "[github rep URL link]"
```

---

## 🏗️ **Project Overview**

**Describe:**

- How this project is connected to the Break Through Tech AI Program
- Your AI Studio host company and the project objective and scope
- The real-world significance of the problem and the potential impact of your work

  This project and team was provided by Break Through Tech AI Program. Estee Lauder is a beauty and fragrance company. "The Estée Lauder Companies (ELC) is a global leader in prestige beauty. We manufacture, market, and sell high-quality skin care, makeup, fragrance, and hair care products, and serve as a steward of consumer-beloved luxury and prestige brands globally".

  The company had created a digital fragrance feature to help customers find a scent that they would like. They had launched the feature in the US and had tracked it's revenue per session (RPS) from before and after the launch, along with their other markets.
  
   The objective of the project is to analyze the performance of the digital AI scent advisor that was launched in the US to provide a recommendation on if Estee Lauder should launch the digital scent advisor into other global markets. We will analyze the performance by using causal inference to see the performance on revenue per session (RPS) with consideration of other factors that could affect it and compare the US RPS with a chosen control market. This is using causal inference. This is done on simulated weekly market data.

  The real-world significance of the problem is finding the necessary data, making appropriate comparisons, and presenting our insights and recommendations in a business sense or technical sense; skills that are very useful and important in any company. The potential impact of our work is helping minimize risks/ problems with sales or improve it when making our recommendations and convincing executives by making appropriate calculations and translating the technical information to business importance.

---

## 📊 **Data Exploration**

**You might consider describing the following (as applicable):**

* The dataset(s) used: origin, format, size, type of data
* Data exploration and preprocessing approaches
* Insights from your Exploratory Data Analysis (EDA)
* Challenges and assumptions when working with the dataset(s)

 You would be able to look at the data files for summary and more information on the data, including the data that was used. We examined the data by first reading the Data dictionary, then inspecting and cleaning it, such as looking for looking for duplicates or null spaces. We then explored it by looking at the different columns and figure out how to use the given information. We then visualized it by checking by graphing it. We found the pilot market, the US, and the launch date were marked by it's own column and that there were 7 markets. There is a revenue per session column and it equals to average order value multiplied by conversion rate; both are also dataset. The data was collected from 2025-2026, every Monday (weekly) and had weeks before and after the launch. We were able to make a graph the overall data but it didn't provide much insight. A challenge we had when working with the dataset was finding what initial insights we could get from the dataset and questions that could help us go to the next step of using the data in the project.


**Potential visualizations to include:**

* Plots, charts, heatmaps, feature visualizations, sample dataset images

**Revenue Per Session Over Time Initial Diagram**
<img width="717" height="350" alt="Screenshot 2026-12-15 at 3 33 00 AM" src="https://github.com/user-attachments/assets/49e78d6f-98a9-49c2-ae7b-52dea9abc9ea" />

**Quantifying Rate of Change of the Revenue Per Session**
<img width="630" height="265" alt="Screenshot 2026-12-15 at 3 44 58 AM" src="https://github.com/user-attachments/assets/b7cd5cfd-a62f-4cca-aff0-c21b2a4f9407" />


---

## 🧠 **Model Development**

**You might consider describing the following (as applicable):**

* Model(s) used (e.g., CNN with transfer learning, regression models)
* Feature selection and Hyperparameter tuning strategies
* Training setup (e.g., % of data for training/validation, evaluation metric, baseline performance)

 The model we chose was the Ordinary Linear Square (OLS) Regression model, a linear regression model that estimates the linear relationship between an independent variable and a dependent variable. Our project includes selecting features that could affect the revenue per session and important for the project, meaning selecting the pilot_market, post_launch, and pilot_market:post_launch when using our regression DiD model. We then increased the amount of features included in our two-way regression DiD model, by selecting market FE variable and week_start FE variable. Our final model included the previous features and anticipation, calculated by the pilot market == 1 and weeks_from_launch == 1 and 2 (2 weeks before launch), and concurrent marketing, selecting paid_media_index variable and promo_intensity variable. All of these variables are included so the model can isolate their effect on the RPS to show a more certain RPS with consideration of uncertainties. 
 The training setup was based on the results from the model as there were some observations that we were supposed to look to to ensure we were implementing our model correctly, such as the P-value is less than or equal to 0.05, in which it means that it's significant, and the 95% confidence interval. Our CA would also critique us if this was not correct.


---

## 📈 **Results & Key Findings**

**You might consider describing the following (as applicable):**

* Performance metrics (e.g., Accuracy, F1 score, RMSE)
* How your model performed
* Insights from evaluating model fairness

  We found that, with the final chosen model, our final RPS lift estimation was +$.209 per session and a 95% confidence interval of [$0.144–$0.275]. **This means that the digital feature caused an increase in the revenue per session**. Since estimation remained positive and the CI does not passes 0.05, it further concludes that this is statistically significant. We were also able to compare the results with our previous models and calculations, to see how much each uncertainty factor had affected the overall results.

 Due to our limitations in unmeasured confounders and the fact that the US is unlike other markets based on our data exploration, we recommend testing the feature in another market not similar to the US, before broader expansion. We should consider expanding slowly to reduce the risk of the uncertainties.

**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

**Result: Model Comparison Chart**

<img width="696" height="331" alt="Screenshot 2026-12-15 at 3 34 30 AM" src="https://github.com/user-attachments/assets/e54a6ce1-c610-415e-b01e-149bd05c2ec3" />


---

## 🚀 **Next Steps**

**You might consider addressing the following (as applicable):**

* What are some of the limitations of your model?
* What would you do differently with more time/resources?
* What additional datasets or techniques would you explore?

  Some limitations of the model was that we could only account for variables that were available or could have been calculated using our dataset. What we can't account for are other unfound confounders that we had not anticipated or were not aware of, such as if there were celebrity endorsements or a redesign of the website during the collecting the data. Unmeasured confounders like these could have caused an RPS increase. We could also acknowledge that if we didn't have the appropriate control market, Canada, that didn't have very similar trends or if an event caused Canada market to differ significantly after the launch, the RPS estimation would have been at least overestimated because we are using the control market to act as if the US didn't receive digital feature.

  If we had more time/ resource, we would have looked more into what causes RPS lift. Our CA offered additional work if time permitted about if a shareholder asks "Is the digital feature causing customers to buy more often, or encouraging customers to buy more expensive things?". This would determine whether the conversion rate or the average order value is what is driving the revenue lift, since both are used to calculate the the RPS. We would do this by using the same model but target each variable instead of RPS and comparing the results. So we would like to explore more into that option and explore other uncertainties. We could even examine further about our own findings about what specifically caused a certain effect, resulting in more validation. We would also like to possibly expand more on our speculative example from our business impact.

 We would also consider learning different techniques for calculating. While we were given the idea of using Difference in differences, the Average Treatment Effect on the Treated (ATT), to calculate the performance, and we would definitely suggest to do so using a project like this, we are curious about other methods to measure or calculate, even if we don't know them.

---

## 📝 **License**

Specify how your project can be used by others. Choose an appropriate license and link it here (e.g., MIT, Apache 2.0). Make sure your Challenge Advisor approves of the selected license type. 

**Example:**
This project is licensed under the MIT License.

---

## 📄 **References** (Optional but encouraged)

Cite relevant papers, articles, or resources that supported your project.

---

## 🙏 **Acknowledgements** (Optional but encouraged)

Thank your Challenge Advisor, host company representatives, TA, and others who supported your project.

Thank you so much to our Challenge Advisor (CA), Luis Saldana, for teaching us and guiding us through the weeks of this exciting and difficult-sounding project, making our experience as a data scientists and with this project much smoother and more enjoyable.

Thank you to our Studio Coach, Pradumna Gautam, for looking out for our group, reminding us of deadlines and feedback, offering technical and professional help and support when we needed it, and being genuinely invested in our work throughout the entire project. Our group is grateful to be supported by you.

Thank you to Break Through Tech and their staff, for matching us up as a group, for this project, and our mentors. This was truly an unforgettable experience that has helped us shape the way for our future careers using machine learning and data science.
