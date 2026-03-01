 ✈️ Airline Route & Loyalty Intelligence
 Airline Network Analytics & High-Value Passenger Prediction
Airlines operate complex global networks where route performance and passenger value directly impact profitability.  
This project analyzes airline operational and passenger loyalty data to identify high-value travel markets and develop predictive insights supporting data-driven airline network planning.

🚀 Quick Project Navigation
📄 Executive Summary → [View Business Summary](reports/Executive_Summary.pdf)  
📊 Data Understanding → notebooks/01_data_understanding.ipynb  
🤖 Modeling & Evaluation → notebooks/02_modeling_high_value_routes.ipynb  
📈 Visual Outputs → outputs/visuals/

🔄 Project Workflow
Business Problem  
→ Data Understanding  
→ Feature Engineering  
→ Exploratory Analysis  
→ Predictive Modeling  
→ Model Interpretation  
→ Business Recommendations

 🎯 Business Problem
Airlines must determine:
- Which routes attract high-value and loyal passengers
- Where premium seating capacity should be optimized
- How operational decisions influence route profitability

This project simulates a real airline analytics scenario by transforming operational flight data into actionable planning intelligence.

 📊 Dataset
The dataset contains airline summer schedule and passenger eligibility information.
 Flight Information
- `FLIGHT_DATE`, `FLIGHT_TIME`, `TIME_OF_DAY`
- `FLIGHT_NO`
 Route & Geography
- `DEPARTURE_STATION_CD`
- `ARRIVAL_STATION_CD`
- `ARRIVAL_COUNTRY`
- `ARRIVAL_REGION`
 Aircraft & Capacity
- `AIRCRAFT_TYPE`
- `HAUL`
- `FIRST_CLASS_SEATS`
- `BUSINESS_CLASS_SEATS`
- `ECONOMY_SEATS`
 Passenger Loyalty Indicators
- `TIER1_ELIGIBLE_PAX`
- `TIER2_ELIGIBLE_PAX`
- `TIER3_ELIGIBLE_PAX`
Passenger tiers act as a proxy for frequent-flyer loyalty.

 ⚙️ Methodology
1. Data Preparation
   - Cleaning and preprocessing
   - Handling missing values

2. Feature Engineering
   - Total seat capacity
   - Premium seat ratio
   - Loyalty score
   - Route-level aggregation

3. Exploratory Data Analysis
   - Route demand patterns
   - Regional behavior comparison
   - Premium vs economy trends

4. Predictive Modeling
   - Logistic Regression and Random Forest
   - High-value route classification

5. Model Evaluation
   - Confusion matrix
   - Precision & recall analysis
   - Feature importance interpretation

 📈 Key Insights
- Business travel corridors (LHR→FRA, LHR→MUC, LHR→ORD) generated the highest loyalty passenger concentrations.
- Loyalty distribution appeared consistent across regions, indicating geography alone is not a strong differentiator.
- Operational characteristics such as haul type and aircraft allocation better explain route value.
- The dataset primarily represents frequent-flyer passengers rather than general travelers.

 🤖 Model Findings & Business Impact
A classification model was developed to predict high-value routes using operational characteristics.
 Model Performance
- Logistic Regression achieved ~66% accuracy on unseen data.
- The model successfully identified most high-value routes.
- Slight over-prediction is acceptable in airline planning where missing profitable routes is costly.

 Key Drivers
- Asian destination routes showed the strongest association with high-value classification.
- Long-haul operations and aircraft allocation influenced premium demand.
- Premium seating configuration supported value prediction.

 Business Interpretation
Route value is driven primarily by network design and destination characteristics, not passenger volume alone.

 💼 Business Recommendations
- Prioritize premium seating allocation on long-haul international routes.
- Use predictive analytics to support network expansion decisions.
- Align aircraft deployment with historically high-value markets.

 🧰 Tools & Technologies
- Python (Pandas, NumPy, Scikit-learn)
- Matplotlib & Seaborn
- Jupyter Notebook
- Git & GitHub

 📂 Repository Structure
airline_route_loyalty_intelligence/
│
├── README.md
├── data/
├── notebooks/
│ ├── 01_data_understanding.ipynb
│ └── 02_modeling_high_value_routes.ipynb
├── outputs/
│ └── visuals/
├── reports/
│ └── Executive_Summary.pdf
└── requirements.txt

 📊 Sample Visualizations
Example outputs include:
- Route demand distribution
- Loyalty analysis
- Premium seating trends
- Feature importance plots

 🚀 Future Improvements
- Deploy model using Streamlit
- Integrate pricing or revenue datasets
- Apply SHAP explainability
- Extend with real-time airline data

 🧠 Skills Demonstrated
- Feature Engineering
- Exploratory Data Analysis
- Classification Modeling
- Model Evaluation
- Business Interpretation
- Data Storytelling

Note: Raw datasets are excluded from the repository. 
Please place data files inside the `/data` folder before running notebooks.

 👩‍💻 Author
Supriya Sonone
Junior Data Scientist | AI & Analytics Enthusiast  
Oslo, Norway
