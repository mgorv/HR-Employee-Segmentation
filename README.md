# 🏢 HR Analytics: Employee Segmentation using Unsupervised Learning

## 📌 Project Overview
Most HR Data Science projects focus on Supervised Learning (predicting *who* will quit). This project takes a different approach by using **Unsupervised Machine Learning** to discover hidden groupings (or "personas") within a company's workforce without relying on pre-defined labels. 

By understanding how employees naturally group together based on their lifestyles and career stages, HR departments can shift from a "one-size-fits-all" retention strategy to highly targeted, persona-based policies.

## 🛠️ Tech Stack & Methodology
* **Language:** Python
* **Libraries:** `pandas` (ETL), `scikit-learn` (Machine Learning), `matplotlib` & `seaborn` (Data Visualization)
* **Pipeline:**
  1. **Data Extraction:** Focused on 5 key continuous features (Age, Income, Experience, Tenure, Commute Distance).
  2. **Scaling:** Applied `StandardScaler` to ensure large figures (like Monthly Income) didn't mathematically overpower smaller figures (like Distance from Home).
  3. **Optimization:** Utilized the **Elbow Method** to determine the mathematically optimal number of clusters (k=4).
  4. **Modeling:** Deployed **K-Means Clustering** to segment 1,470 employees into distinct groups.

## 📊 The 4 Employee "Tribes" Discovered
The algorithm successfully segmented the workforce into four highly distinct personas:

1. 🌱 **Tribe 0: "The Young Rookies"** * **Profile:** Average age 29, ~5 years of total experience.
   * **Insights:** They have the lowest salary but the shortest commute (~5.5 miles). They are the entry-level foundation of the company.

2. 🚗 **Tribe 1: "The Road Warriors"**
   * **Profile:** Mid-level employees with extreme commutes.
   * **Insights:** Driving an average of **22.1 miles** to work every single day. This group is at the highest risk for commute-related burnout.

3. 🏢 **Tribe 2: "The Core Professionals"**
   * **Profile:** The stable backbone of the organization.
   * **Insights:** Around 40 years old, 7+ years of tenure at the company, making a solid mid-level income with short commutes.

4. 💼 **Tribe 3: "The Veteran Bosses"**
   * **Profile:** Senior leadership and highly experienced staff.
   * **Insights:** Average age 48, 25+ years of experience, and earning nearly triple the salary of the entry-level groups (~$15,450/month).

## 💡 Business Impact & Recommendations
By identifying these specific groups, HR can implement targeted interventions to improve retention. 

**Example Intervention:** "The Road Warriors" are spending hours in traffic weekly. Implementing a targeted Hybrid or Work-From-Home policy specifically for this demographic could drastically reduce burnout and improve retention rates for mid-level talent.

## 🚀 How to Run the Notebook
1. Clone the repository.
2. Ensure you have the `WA_Fn-UseC_-HR-Employee-Attrition.csv` file in the same directory.
3. Run the Jupyter Notebook to see the ETL pipeline, the Elbow Method graph, and the cluster visualizations.
