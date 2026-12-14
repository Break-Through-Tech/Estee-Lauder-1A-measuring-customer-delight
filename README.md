# AI Studio Challenge Project Title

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

---

## 👩🏽‍💻 **Setup and Installation**

**Provide step-by-step instructions so someone else can run your code and reproduce your results. Depending on your setup, include:**

* How to clone the repository
* How to install dependencies
* How to set up the environment
* How to access the dataset(s)
* How to run the notebook or scripts

---

## 🏗️ **Project Overview**

**Describe:**

- How this project is connected to the Break Through Tech AI Program
- Your AI Studio host company and the project objective and scope
- The real-world significance of the problem and the potential impact of your work

  This project and team was provided by Break Through Tech AI Program. Estee Lauder is a beauty and fragrance company. "The Estée Lauder Companies (ELC) is a global leader in prestige beauty. We manufacture, market, and sell high-quality skin care, makeup, fragrance, and hair care products, and serve as a steward of consumer-beloved luxury and prestige brands globally".
  
   The objective of the project is to analyze the performance of the digital AI scent advisor that was launched in the US to provide a recommendation on if Estee Lauder should launch the digital scent advisor into other global markets. We will analyze the performance by using causal inference to see the performance on revenue per session (RPS) with consideration of other factors that could affect it and compare the US RPS with a chosen control market. This is done on simulated weekly market data.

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

**Potential visualizations to include:**

* Confusion matrix, precision-recall curve, feature importance plot, prediction distribution, outputs from fairness or explainability tools

---

## 🚀 **Next Steps**

**You might consider addressing the following (as applicable):**

* What are some of the limitations of your model?
* What would you do differently with more time/resources?
* What additional datasets or techniques would you explore?

* 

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
