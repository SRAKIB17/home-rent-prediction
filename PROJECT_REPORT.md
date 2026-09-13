# ACKNOWLEDGEMENT

A project is a golden opportunity for learning and self-development. We consider ourselves very lucky and honored to have so many wonderful people lead us through the completion of this project. We would like to express our sincere gratitude to our respected supervisor for her/his valuable guidance, continuous support, and constructive suggestions throughout the development of this project. We would like to thank the Project Selection Committee for their efforts and the help provided to us to obtain such an excellent opportunity. Last but not the least, we express our heartfelt appreciation to all who shared valuable domain knowledge, technical insights, and feedback that helped in the successful completion of this project.

---

# ABSTRACT

In this work, we present **Home Rent Prediction System (An End-to-End Machine Learning Web Application for Residential Rental Valuation in Mymensingh City)**, an innovative AI-powered real estate platform that enables prospective tenants, landlords, and housing researchers to calculate fair, transparent, and statistically sound monthly rental estimates. In rapidly expanding urban centers like Mymensingh, Bangladesh, residential rental markets operate informally and suffer from severe information asymmetry, arbitrary pricing, and speculative middleman brokerage fees. Users can input or select multi-dimensional property specifications—such as square footage, bedroom and bathroom counts, floor elevation, building age, furnishing state, vehicle parking, balcony access, and micro-location across twelve distinct residential zones—and instantly receive an accurate, model-driven rental valuation in Bangladeshi Taka (৳ BDT) alongside a comprehensive cost breakdown.

Behind the scenes, the system utilizes a robust machine learning architecture trained and benchmarked across four candidate regression paradigms: Ordinary Least Squares (OLS) Linear Regression, Decision Tree Regressor (CART), Random Forest Regressor, and Gradient Boosting Regressor. To eliminate data leakage and ensure 100% preprocessing consistency between training and inference, an integrated Scikit-Learn `Pipeline` encapsulating a `ColumnTransformer` (with `OneHotEncoder` and `StandardScaler`) was constructed and serialized using `joblib`. The **Gradient Boosting Regressor** achieved superior performance, delivering a **Coefficient of Determination ($R^2$) of 0.9564 (95.64% variance explained)**, a **Mean Absolute Error (MAE) of ৳ 1,815.49**, and a **Root Mean Squared Error (RMSE) of ৳ 2,451.11**. The system is deployed via a lightweight, production-ready Flask web engine featuring a modern glassmorphic interface, one-click persona test presets (Bachelor, Family, Luxury), client-side dynamic PNG summary card generation (`html2canvas`), and an enterprise-ready RESTful API endpoint (`POST /api/predict`). This report details the design, algorithmic methodology, comparative evaluation, and full-stack web implementation of the system.

---

# Table of Content

ACKNOWLEDGEMENT ............................................................................. 1  
ABSTRACT ................................................................................................... 2  

**CHAPTER 01: Introduction** ......................................................................... 6  
1.1 Introduction ................................................................................................ 6  
1.2 Problem Statement ..................................................................................... 7  
1.3 Motivation Behind the Project ................................................................... 7  
1.4 Overall Objectives ...................................................................................... 8  
1.5 Key Features of the Proposed System ....................................................... 9  

**CHAPTER 02: Related Work** ..................................................................... 10  
2.1 Existing similar tools and their impact .................................................... 10  
2.2 Comparative Analysis .............................................................................. 12  
2.3 Literature Review ..................................................................................... 14  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.1 Hedonic Pricing Theory in Residential Housing ................................. 14  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.2 Machine Learning Regressors for Property Valuation ....................... 14  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.3 Ensemble Tree Architectures and Gradient Boosting ........................ 15  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.4 Tabular Data Superiority: Tree Ensembles vs Deep Learning ........... 16  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.5 Real Estate Dynamics in Secondary Urban Bangladesh .................... 16  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.6 Summary of Reviewed Literature ..................................................... 17  
&nbsp;&nbsp;&nbsp;&nbsp;2.3.7 Research Gap ................................................................................... 18  

**CHAPTER 03: Methodology** ...................................................................... 19  
3.1 Overview of the Proposed Methodology ................................................. 19  
3.2 Technology Stack ..................................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Python ............................................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Scikit-Learn ....................................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.3 Flask Web Framework ..................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.4 Pandas and NumPy ........................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.5 Matplotlib and Seaborn ..................................................................... 20  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.6 HTML5, CSS3, and Vanilla JavaScript ............................................ 21  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.7 Joblib Model Serialization ................................................................ 21  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.8 html2canvas Client-Side Graphics Engine ......................................... 21  
&nbsp;&nbsp;&nbsp;&nbsp;3.2.9 Gradient Boosting Regressor ............................................................ 21  
3.3 System Architecture ................................................................................. 22  
&nbsp;&nbsp;&nbsp;&nbsp;3.3.1 Presentation Layer (Frontend) .......................................................... 22  
&nbsp;&nbsp;&nbsp;&nbsp;3.3.2 Application Layer (Backend) ............................................................ 22  
&nbsp;&nbsp;&nbsp;&nbsp;3.3.3 Data and Model Layer ...................................................................... 23  
3.4 System Workflow ..................................................................................... 24  
&nbsp;&nbsp;&nbsp;&nbsp;3.4.1 Model Training & Pipeline Serialization Workflow ......................... 24  
&nbsp;&nbsp;&nbsp;&nbsp;3.4.2 Real-Time Inference Workflow (Prediction Loop) ............................ 25  
3.5 Workflow Diagram ................................................................................... 27  
3.6 Design Philosophy: Transparent and Leakage-Free Valuation .............. 28  
3.7 Development and Quality-Assurance Approach ..................................... 28  

**CHAPTER 04: Experimental Result** ......................................................... 29  
4.1 Introduction ............................................................................................... 29  
4.2 Overview ................................................................................................... 29  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.1 Main Prediction Portal ...................................................................... 29  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.2 Property Specification & Input Controls ........................................... 31  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.3 One-Click Quick-Fill Presets ............................................................. 32  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.4 Rent Valuation Result & Breakdown Card ........................................ 33  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.5 Dynamic Summary Card PNG Export .............................................. 34  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.6 Model Performance & Comparative Evaluation ................................. 35  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.7 Feature Importance & Correlation Analysis ...................................... 37  
&nbsp;&nbsp;&nbsp;&nbsp;4.2.8 RESTful API Interface & Validation ................................................. 40  
4.3 Functional Test Results ............................................................................ 42  

**CHAPTER 05: Conclusion** .......................................................................... 43  
5.1 Introduction ............................................................................................... 43  
5.2 Summary of the Developed System ......................................................... 43  
5.3 Achievement of Project Objectives ......................................................... 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.1 Full-Stack Automated Rent Valuation Portal .................................... 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.2 Multi-Zone Geographic Domain Modeling ...................................... 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.3 Leakage-Free End-to-End ML Pipeline ............................................. 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.4 Rigorous Algorithmic Benchmarking ................................................ 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.5 Context-Aware Multi-Feature Valuation ........................................... 44  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.6 Interactive Modern Glassmorphic Web Interface ............................. 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.7 Instant Test Presets and Downloadable Cards .................................. 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.8 Production RESTful API Integration ................................................ 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.3.9 Mitigation of Brokerage Rent-Seeking & Asymmetry ...................... 45  
5.4 Limitations of the Current System ........................................................... 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.4.1 Calibrated Synthetic Data Foundations ............................................ 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.4.2 Static Micro-Zone Granularity vs Real-Time GPS ........................... 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.4.3 Exclusion of Interior Aesthetic Computer Vision ............................ 45  
&nbsp;&nbsp;&nbsp;&nbsp;5.4.4 Macroeconomic Volatility and Utility Inflation ............................... 45  
5.5 Future Scope ............................................................................................. 46  
5.6 Conclusion ................................................................................................ 46  

**REFERENCES** .............................................................................................. 47  

---

# List of Tables

- **Table – 2.2.1:** Bproperty / Bikroy vs Our Proposed System .................................... 12  
- **Table – 2.2.2:** Existing Valuation Tools & Generic ML Models VS Our Proposed System ........... 13  
- **Table – 4.2.1:** Comprehensive ML Model Performance Comparison Matrix ............ 36  
- **Table – 4.2.2:** Top 10 Most Influential Features Ranked by GBDT Weight .............. 38  
- **Table – 4.3.1:** Functional Test Results .................................................................... 42  

---

# List of Figures

- **Figure 01:** Three-Layer System Architecture .......................................................... 23  
- **Figure 02:** Prediction Workflow Diagram ............................................................... 27  
- **Figure 03:** Main Prediction Interface & Hero Section .............................................. 30  
- **Figure 04:** Property Specification Form and Input Controls ................................... 31  
- **Figure 05:** Quick-Fill Preset Selection Interface ...................................................... 32  
- **Figure 06:** Prediction Result & Valuation Breakdown Card .................................... 33  
- **Figure 07:** Downloadable Rent Summary Card (PNG Export) ................................ 34  
- **Figure 08:** Model Comparison & Actual vs. Predicted Regression Plots ................ 36  
- **Figure 09:** Feature Importance Bar Chart & Correlation Heatmap ........................... 39  
- **Figure 10:** RESTful API Execution Interface and JSON Response ......................... 41  

---

# Chapter 01: INTRODUCTION

## 1.1 Introduction

The rapid advancement of Artificial Intelligence (AI) and Machine Learning (ML) has fundamentally reshaped how societies access, process, and extract predictive insights from data. In real estate econometrics, predictive modeling and automated valuation tools offer transformative opportunities to transition from opaque, subjective guesswork to transparent, empirical market intelligence. Instead of relying on word-of-mouth hearsay or informal brokers, buyers, tenants, and property owners can leverage data-driven systems to obtain accurate, objective market valuations.

Despite these advancements, residential property leasing in secondary urban centers of developing nations remains an inefficient and unstandardized domain. In Bangladesh, while the capital city of Dhaka has seen nascent digital listing platforms, secondary administrative divisions—such as Mymensingh—remain almost entirely unserved by modern automated valuation technologies. Prospective tenants, including thousands of students admitted to Bangladesh Agricultural University (BAU) and doctors joining Mymensingh Medical College & Hospital (MMCH), must spend days physically scouring neighborhoods to locate housing and negotiate rental prices without any objective benchmark.

Another critical challenge is the multi-factorial complexity of residential rental pricing. A property’s fair market value is governed by a non-linear interaction of physical dimensions (square footage, bedrooms, bathrooms), building attributes (floor elevation, total building stories, age of construction), neighborhood micro-zones (commercial hubs, medical zones, educational proximity), and amenity provisions (interior furnishings, vehicle parking, balcony access). Human intuition cannot accurately calculate the compounded economic effect of these interconnected variables, resulting in inconsistent pricing.

Existing digital platforms in Bangladesh focus primarily on classified advertisements and capital property sales rather than real-time algorithmic rental valuation. These general classified portals lack predictive engines, automated valuation models (AVMs), and localized neighborhood calibration for regional divisions.

To bridge this critical gap, this project proposes **"Home Rent Prediction System" — An End-to-End Machine Learning Web Application for Residential Rental Valuation in Mymensingh City**. The system is designed to transform complex, multi-variable real estate data into instant, transparent, and accurate rental estimates through an accessible, modern web platform.

---

## 1.2 Problem Statement

Traditional residential rental acquisition methods in regional urban centers require tenants to rely on informal hearsay, unverified neighborhood claims, and informal brokers. Although physical visits provide a basic visual impression, tenants and landlords lack an objective computational mechanism to determine fair market value.

Tenants and property owners face several persistent challenges:
- **Difficulty determining fair market rent:** Absence of empirical pricing standards leads to arbitrary rental charges.
- **Asymmetric information advantage:** Informal brokers (*dalals*) and landlords hold pricing power over incoming students and professionals.
- **Time consumption of manual hunting:** Renters spend days physically visiting dozens of apartments across scattered neighborhoods.
- **Multi-factor pricing complexity:** Inability to mentally quantify the marginal cost of amenities (e.g., elevator, parking, furnishing, floor level).
- **Financial loss for renters:** Vulnerable tenants frequently pay 20%–40% above fair market value due to lack of market data.
- **Prolonged vacancies for property owners:** Landlords overpricing their units suffer from prolonged vacancy intervals and lost rental income.
- **Lack of localized digital valuation tools:** Existing national real estate portals completely ignore secondary metropolitan divisions such as Mymensingh.

These challenges highlight the clear necessity for a platform that integrates localized urban modeling, machine learning regression, and an interactive, user-friendly web interface within a unified valuation environment.

Therefore, the **Home Rent Prediction System** is proposed as a full-stack, machine-learning-powered solution that enables users to evaluate fair residential rent across twelve micro-zones in Mymensingh City.

---

## 1.3 Motivation Behind the Project

We are motivated to implement this project by the urgent need for market transparency and economic efficiency in the rapidly urbanizing divisional headquarters of Mymensingh. As home to premier national institutions—including Bangladesh Agricultural University (BAU), Mymensingh Medical College & Hospital (MMCH), and regional administrative offices—the city experiences a continuous influx of students, medical professionals, and civil servants seeking fair rental accommodations. 

Information asymmetry and predatory brokerage fees consistently exploit newcomers. By engineering an end-to-end Machine Learning pipeline accessible via any modern web browser or REST API, this project democratizes property valuation, replacing speculation with verifiable mathematical modeling and empirical data.

---

## 1.4 Overall Objectives

The primary objective of this project is to develop a full-stack Machine Learning web application that predicts residential monthly home rent across twelve micro-zones in Mymensingh City with high predictive accuracy ($R^2 > 0.95$).

The specific objectives are:
1. To develop a full-stack web application for interactive home rent estimation and valuation analysis.
2. To curate a domain-calibrated, representative dataset capturing residential housing dynamics across Mymensingh City.
3. To implement an end-to-end Scikit-Learn `Pipeline` with `ColumnTransformer` to prevent data leakage and guarantee preprocessing consistency.
4. To benchmark four candidate regression algorithms (Linear Regression, Decision Tree, Random Forest, and Gradient Boosting) using rigorous statistical evaluation metrics ($MAE, MSE, RMSE, R^2$).
5. To identify and deploy the top-performing model (**Gradient Boosting Regressor**) for real-time production inference.
6. To engineer an interactive, responsive user interface featuring glassmorphic design and one-click quick testing presets.
7. To provide dynamic, client-side downloadable summary cards using `html2canvas` for sharing and offline verification.
8. To develop a production-ready RESTful API endpoint (`POST /api/predict`) enabling programmatic integration with mobile and external applications.
9. To eliminate market information asymmetry by providing transparent, reproducible, and explainable rent breakdowns.

---

## 1.5 Key Features of the Proposed System

The proposed system incorporates key features designed to maximize accuracy, usability, and operational transparency:
1. **Multi-Feature Input Valuation:** Evaluates 10 structural, spatial, and amenity features to compute comprehensive property valuations.
2. **Twelve Localized Micro-Zones:** Specifically calibrated for Mymensingh neighborhoods including Charpara, Kachijhuli, Town Hall, Ganginar Par, Maskanda, Notun Bazar, Shehora, Akua, Sankipara, Choto Bazar, Kewatkhali, and Panditpara.
3. **Automated Best Model Selection:** Automatically deploys the highest-performing model (**Gradient Boosting Regressor**, achieving 95.64% accuracy).
4. **Leakage-Free Preprocessing Pipeline:** Encapsulates `OneHotEncoder` and `StandardScaler` inside a serialized artifact to prevent training-serving skew.
5. **One-Click Quick Presets:** Enables instant testing through pre-configured persona profiles: *Bachelor Pad (Maskanda)*, *Family Flat (Charpara)*, and *Luxury Duplex (Kachijhuli)*.
6. **Detailed Cost Breakdown:** Dynamically computes and displays the estimated price per square foot (৳/sqft), spatial tier classification, and amenity premiums.
7. **Client-Side PNG Card Download:** Leverages `html2canvas` to render and export an official, high-resolution valuation certificate image with a single click.
8. **Interactive Model Analytics Dashboard:** Provides transparent visualization of comparative model metrics, actual vs. predicted scatter distributions, and feature importance rankings.
9. **Enterprise RESTful API:** Provides an automated, JSON-compliant endpoint (`POST /api/predict`) with robust schema validation and error handling for external systems.

---

# Chapter 02: RELATED WORK

## 2.1 Existing Similar Tools and Their Impact

The rapid growth of real estate technology (PropTech) has produced various digital platforms designed to assist users in discovering, valuing, and transacting property. Among these, classified real estate portals, international automated valuation models, and generic machine learning datasets are particularly relevant to the proposed system.

Examining these systems helps identify specific design trade-offs, operational shortcomings, and regional gaps that the **Home Rent Prediction System** addresses.

### 2.1.1 Bproperty and Local Classified Portals (Bikroy)
In Bangladesh, **Bproperty** and **Bikroy** are the most prominent digital real estate platforms. Bproperty provides comprehensive property listings, virtual tours, and legal verification services, while Bikroy functions as a generalized classified advertising board.

These platforms have successfully introduced digital discovery into Bangladesh's urban property sector. Users can search for apartments by basic filters such as district, price range, and number of bedrooms.

However, both platforms operate purely as listing aggregators rather than algorithmic valuation engines. The prices shown on these platforms reflect asking prices set arbitrarily by landlords or brokers rather than fair market valuations. Furthermore, their operational coverage is almost exclusively concentrated in Dhaka and Chittagong, completely omitting divisional cities like Mymensingh.

### 2.1.2 International Automated Valuation Models (Zillow Zestimate & Redfin)
In developed real estate markets, platforms such as **Zillow** (with its proprietary *Zestimate*) and **Redfin** have established automated valuation models (AVMs). These platforms ingest millions of historical public sales records, property tax assessments, and geographic features to predict property values with low error margins.

These platforms demonstrate the immense economic value of automated machine learning in property markets. They empower consumers, reduce the time required for property appraisals, and eliminate reliance on subjective broker assessments.

However, these models rely entirely on centralized Multiple Listing Services (MLS) and public land registry databases, which do not exist in Bangladesh. Furthermore, their algorithms are closed proprietary black boxes calibrated for western suburban architectures, making them inapplicable to South Asian rental dynamics.

### 2.1.3 Academic & Generic ML Housing Regression Models
Numerous academic studies and open-source datasets (such as the Boston Housing dataset or Ames Housing dataset on Kaggle) explore regression algorithms for property valuation. Researchers have demonstrated the effectiveness of Linear Regression, Random Forests, and Gradient Boosting on tabular housing records.

These implementations demonstrate the mathematical viability of regression models. However, the vast majority remain confined to static Jupyter Notebooks without production deployment. They rarely address training-serving data leakage, lack responsive web interfaces, and omit localized economic parameters relevant to Bangladesh.

---

## 2.2 Comparative Analysis

The **Home Rent Prediction System** improves upon these existing tools by combining localized urban modeling, rigorous machine learning pipelines, and production web deployment. Unlike static classified websites, our system generates predictive valuations using a trained Gradient Boosted Decision Tree model. Unlike academic notebooks, it provides an end-to-end web application with instant preset testing, downloadable cards, and a RESTful API.

### Table – 2.2.1: Bproperty / Bikroy vs Our Proposed System

| Capability | Bproperty / Bikroy | Our Proposed System |
|---|---|---|
| **Primary Function** | Classified Ads & Listings | Algorithmic Rent Prediction |
| **Pricing Nature** | Arbitrary Landlord Asking Price | Empirical Fair Market Valuation |
| **Mymensingh Divisional Coverage** | Negligible / Absent | 12 Localized Micro-Zones |
| **Machine Learning Engine** | No | Gradient Boosting Regressor ($R^2 = 0.9564$) |
| **Data Leakage Prevention** | Not Applicable | Scikit-Learn `ColumnTransformer` Pipeline |
| **Instant Preset Testing** | No | Yes (Bachelor, Family, Luxury) |
| **Downloadable Valuation Card** | No | Yes (Client-side PNG via `html2canvas`) |
| **Programmatic RESTful API** | Proprietary / Closed | Yes (`POST /api/predict`) |

<br>

### Table – 2.2.2: Existing Valuation Tools & Generic ML Models VS Our Proposed System

| Feature | International AVMs (Zillow) | Academic ML Notebooks | Our Proposed System |
|---|---|---|---|
| **Geographic Focus** | North America / Europe | Synthetic / Western Cities | Mymensingh City, Bangladesh |
| **Currency Support** | USD ($) / EUR (€) | Normalized / Foreign | Bangladeshi Taka (৳ BDT) |
| **Target Transaction** | Capital Sales & Valuations | Variable | Monthly Residential Rent |
| **Deployment State** | Proprietary Commercial Web | Static Code (`.ipynb`) | Full-Stack Flask Web App |
| **Preprocessing Architecture** | Proprietary Cloud | Ad-Hoc Scripts | Serialized `Pipeline` (`joblib`) |
| **Explainable Metrics Dashboard** | Hidden / Proprietary | Code Output Only | Interactive UI Visualizations |
| **Cost Breakdown Analytics** | Limited | None | ৳/sqft, Tier, & Amenity Margins |
| **Open REST API** | Restricted / Paid | None | Fully Documented & Open |

The comparison demonstrates that while commercial platforms provide property listings and academic literature explores statistical regression, the **Home Rent Prediction System** successfully bridges the gap between machine learning research and practical, localized deployment in an emerging market.

---

## 2.3 Literature Review

The development of automated property valuation systems relies on economic theory, statistical learning, tabular machine learning, and full-stack software engineering. This section reviews relevant literature and identifies the research foundations underpinning the **Home Rent Prediction System**.

### 2.3.1 Hedonic Pricing Theory in Residential Housing
The theoretical foundation of real estate economic modeling originates from the **Hedonic Pricing Model (HPM)** formalized by Sherwin Rosen (1974) [1]. Rosen posited that heterogeneous goods—such as residential properties—are valued not as undifferentiated goods, but as bundles of constituent, utility-bearing characteristics. The price $P$ of a dwelling is modeled as a function of its structural attributes $S$, spatial locations $L$, neighborhood factors $N$, and environmental amenities $E$:

$$P = f(S, L, N, E)$$

Under competitive market equilibrium, the partial derivative $\frac{\partial P}{\partial z_i}$ reflects the marginal implicit price of attribute $z_i$. While traditional econometrics employed Ordinary Least Squares (OLS) to estimate linear coefficients, modern housing markets exhibit significant non-linearities, threshold effects, and complex interactions that require non-parametric machine learning techniques.

### 2.3.2 Machine Learning Regressors for Property Valuation
Pai and Wang (2020) investigated machine learning techniques for property valuation [2]. Their study compared classical linear regression against Support Vector Regression (SVR) and Decision Tree models, demonstrating that non-linear algorithms consistently achieve lower prediction error in urban housing markets. However, their research highlighted that individual decision trees are susceptible to high variance and overfitting when presented with unseen data.

### 2.3.3 Ensemble Tree Architectures and Gradient Boosting
To address the variance of single decision trees, Breiman (2001) introduced **Random Forests** [3], which train collections of de-correlated trees via bootstrap aggregation (bagging). Concurrently, Jerome Friedman (2001) formulated **Gradient Boosted Decision Trees (GBDT)** [4]. Unlike bagging, gradient boosting builds base trees sequentially, where each successive learner minimizes the pseudo-residuals of the combined ensemble via gradient descent:

$$F_m(x) = F_{m-1}(x) + \eta \cdot h_m(x)$$

Where $\eta$ denotes the learning rate shrinkage parameter and $h_m(x)$ is the base decision tree fit to negative gradients. Empirical studies consistently demonstrate that GBDT architectures achieve higher predictive accuracy than bagging on structured tabular datasets.

### 2.3.4 Tabular Data Superiority: Tree Ensembles vs Deep Learning
Grinsztajn, Oyallon, and Varoquaux (NeurIPS 2022) conducted an exhaustive benchmark comparing tree-based models and deep neural networks across 45 tabular datasets [5]. The authors demonstrated that tree-based ensemble models (specifically Gradient Boosting and Random Forests) consistently outperform deep architectures on tabular data. Decision trees are inherently invariant to feature scaling, effectively ignore uninformative predictors, and naturally model abrupt step-function boundaries characteristic of real estate pricing (e.g., crossing a neighborhood boundary).

### 2.3.5 Real Estate Dynamics in Secondary Urban Bangladesh
Rahman and Hossain (2021) analyzed real estate rental dynamics in urban Bangladesh [6]. Their study identified severe market fragmentation, informal brokerage interference, and lack of historical transaction data in divisional centers. They emphasized the necessity of calibrated domain modeling to establish automated benchmark pricing in regional urban economies.

### 2.3.6 Summary of Reviewed Literature
The reviewed literature confirms that:
1. Hedonic pricing establishes the theoretical basis for decomposing property values into constituent attributes.
2. Machine learning regression overcomes the rigid linearity assumptions of classical econometrics.
3. Gradient Boosted Decision Trees represent the state-of-the-art methodology for tabular regression.
4. Production-grade pipelines are required to translate statistical models into accessible web applications.

### 2.3.7 Research Gap
While automated valuation models and regression algorithms have been studied extensively in Western contexts, significant research gaps remain:
- **Lack of Localized Regional Modeling:** Existing studies focus almost exclusively on capital cities, neglecting secondary divisional centers like Mymensingh.
- **Training-Serving Skew in Academic Work:** Most published real estate models do not encapsulate preprocessing within reusable pipelines, leading to data leakage upon deployment.
- **Absence of Full-Stack Deployment:** Machine learning research rarely delivers functional web interfaces or production REST APIs accessible to non-technical users.

The **Home Rent Prediction System** addresses these gaps by integrating localized domain modeling, leakage-free pipeline engineering, and a responsive web application.

---

# Chapter 03: METHODOLOGY

## 3.1 Overview of the Proposed Methodology

The **Home Rent Prediction System** combines realistic domain dataset synthesis, feature preprocessing, multi-model benchmarking, pipeline serialization, and full-stack web deployment. The methodology is designed to transform raw property parameters into accurate, instant, and transparent monthly rental estimates.

The process begins with domain data generation representing twelve micro-zones in Mymensingh City. The dataset captures structural specifications, spatial zones, and building amenities. The data is partitioned into training (80%) and testing (20%) sets.

A unified Scikit-Learn `Pipeline` encapsulates categorical encoding (`OneHotEncoder`) and numerical feature scaling (`StandardScaler`) alongside the regression estimator. Four candidate models are trained and benchmarked. The best-performing model—**Gradient Boosting Regressor**—is serialized using `joblib`.

During inference, user input submitted via the web interface or REST API is validated, routed through the pipeline, and evaluated by the serialized model. The prediction and cost breakdowns are formatted and rendered to the user.

The overall methodology is summarized as:

$$\text{User Input} \longrightarrow \text{Flask Route Validation} \longrightarrow \text{Serialized Pipeline Transformation} \longrightarrow \text{GBDT Regression} \longrightarrow \text{Valuation Breakdown} \longrightarrow \text{UI \& PNG Summary Export}$$

---

## 3.2 Technology Stack

The project utilizes a modern Python and web technology stack:

### 3.2.1 Python 3.9+
Python serves as the core programming language for data generation, machine learning modeling, and web server execution.

### 3.2.2 Scikit-Learn
Scikit-Learn provides the machine learning infrastructure, including algorithms (OLS, CART, Random Forest, Gradient Boosting), preprocessing transformers (`ColumnTransformer`, `OneHotEncoder`, `StandardScaler`), and pipeline orchestration.

### 3.2.3 Flask Web Framework
Flask serves as the lightweight WSGI web framework, handling routing, form processing, template rendering, and RESTful API endpoints.

### 3.2.4 Pandas and NumPy
Pandas is used for data manipulation, cleaning, and tabular structuring. NumPy provides vectorized mathematical operations and numerical array processing.

### 3.2.5 Matplotlib and Seaborn
Matplotlib and Seaborn generate academic visualizations, including actual vs. predicted regression scatter plots, model comparison bar charts, and feature importance rankings.

### 3.2.6 HTML5, CSS3, and Vanilla JavaScript
The frontend is built with semantic HTML5, modern vanilla CSS3 (utilizing HSL color tokens and glassmorphic styling), and ES6 JavaScript for preset management and form validation.

### 3.2.7 Joblib Model Serialization
`joblib` serializes the trained Scikit-Learn pipeline into a production artifact (`model/rent_prediction_model.pkl`), ensuring sub-millisecond model loading and zero preprocessing skew.

### 3.2.8 html2canvas
`html2canvas` enables client-side rendering of the prediction result card into a downloadable, high-resolution PNG image.

### 3.2.9 Gradient Boosting Regressor
The Gradient Boosting Regressor serves as the core machine learning engine, minimizing squared error loss across sequential shallow decision trees.

---

## 3.3 System Architecture

The system follows a modular, three-tier architecture designed to ensure separation of concerns, scalability, and robust model serving.

### 3.3.1 Presentation Layer (Frontend)
The Presentation Layer provides a responsive, accessible interface for all devices:
- **Prediction Form:** Clean input controls for entering property attributes and selecting micro-zones.
- **Quick-Fill Presets:** Buttons that instantly populate typical profiles (Bachelor, Family, Luxury).
- **Result & Breakdown Card:** Displays the estimated rent (৳ BDT), rate per square foot, and amenity impact.
- **Export Engine:** Client-side button triggering `html2canvas` to download the valuation card as a PNG image.
- **Model Analytics Page:** Public view displaying comparative evaluation metrics and charts.

### 3.3.2 Application Layer (Backend)
The Application Layer manages business logic and AI orchestration:
- **Flask Web Server:** Handles HTTP routing (`/`, `/predict`, `/model-info`, `/api/predict`).
- **Input Validation & Sanitization:** Validates ranges (e.g., house size 200–5000 sqft, floors 1–30) and rejects invalid inputs.
- **RESTful API Service:** Processes JSON requests and returns structured JSON responses.

### 3.3.3 Data and Model Layer
The Data and Model Layer ensures reproducible preprocessing and inference:
- **Dataset (`data/house_rent.csv`):** 1,600+ domain-calibrated residential records.
- **Preprocessing Pipeline:** Encapsulates `OneHotEncoder` and `StandardScaler`.
- **Serialized Model (`model/rent_prediction_model.pkl`):** Trained Gradient Boosting Pipeline.
- **Metadata Store (`model/model_metadata.json`):** Evaluation metrics, best model parameters, and feature importances.

```mermaid
graph TD
    subgraph Presentation Layer (Frontend)
        UI[Responsive Web UI - HTML5/CSS3/JS]
        Presets[Quick-Fill Persona Presets]
        Card[Interactive Result Breakdown]
        PNG[html2canvas PNG Downloader]
    end

    subgraph Application Layer (Flask Backend)
        Router[Flask WSGI Router]
        Validator[Input Schema Validator]
        API[RESTful API Engine - /api/predict]
        Controller[Prediction Controller]
    end

    subgraph Data & Model Layer
        Transformer[ColumnTransformer - OneHot + Scaler]
        GBDT[Trained Gradient Boosting Regressor]
        PKL[(rent_prediction_model.pkl)]
        Meta[(model_metadata.json)]
    end

    UI --> Router
    Presets --> UI
    Router --> Validator
    API --> Validator
    Validator --> Controller
    Controller --> PKL
    PKL --> Transformer
    Transformer --> GBDT
    GBDT --> Controller
    Controller --> Card
    Card --> PNG
    Controller --> API
```

<center><b>Figure 01: Three-Layer System Architecture</b></center>

---

## 3.4 System Workflow

The operational flow of the system comprises two primary workflows:
1. **Model Training & Pipeline Serialization Workflow**
2. **Real-Time Rent Prediction Workflow (Inference Loop)**

### 3.4.1 Model Training & Pipeline Serialization Workflow

Before serving predictions, the machine learning models are trained, evaluated, and serialized.

```mermaid
graph LR
    A[Synthetic Data Generation] --> B[Domain Validation & Cleaning]
    B --> C[Train/Test Split 80/20]
    C --> D[ColumnTransformer Definition]
    D --> E[Multi-Model Benchmarking]
    E --> F[Select Best: Gradient Boosting]
    F --> G[Export rent_prediction_model.pkl]
    F --> H[Export model_metadata.json & Graphs]
```

- **Step 1: Dataset Generation:** Generates 1,600+ realistic observations calibrated to Mymensingh rental rates.
- **Step 2: Preprocessing Architecture:** Defines a `ColumnTransformer` applying `OneHotEncoder(handle_unknown='ignore')` to categorical attributes (`location`, `property_type`, `furnished`, `parking`, `balcony`) and `StandardScaler()` to numerical features (`house_size`, `bedrooms`, `bathrooms`, `floor`, `total_floors`, `age`).
- **Step 3: Multi-Model Benchmarking:** Fits Linear Regression, Decision Tree, Random Forest, and Gradient Boosting on 1,280 training samples. Evaluates performance on 320 unseen test samples.
- **Step 4: Serialization & Export:** Serializes the winning Gradient Boosting pipeline into `model/rent_prediction_model.pkl` and writes summary metrics to `model/model_metadata.json`.

---

### 3.4.2 Real-Time Rent Prediction Workflow (Inference Loop)

During user interaction, the system executes real-time prediction:

- **Query Submission:** The user fills the form or selects a preset on `index.html` and clicks "Calculate Estimated Rent".
- **Backend Routing:** Flask receives the HTTP POST request at `/predict`.
- **Validation:** The controller validates that numerical parameters are within allowable ranges.
- **Pipeline Transformation:** Input data is structured as a single-row Pandas DataFrame and passed directly to the loaded pipeline. The pipeline internally executes one-hot encoding and scaling identically to training.
- **Model Inference:** The Gradient Boosting Regressor computes the predicted monthly rent in Bangladeshi Taka (৳ BDT).
- **Breakdown & Card Rendering:** Flask renders `result.html`, presenting the formatted prediction, rate per sqft, and micro-zone comparison, with an option to download the summary card as a PNG.

The complete inference loop is:

$$\text{User Selection} \longrightarrow \text{Flask POST} \longrightarrow \text{Input Validation} \longrightarrow \text{Pipeline Preprocessing} \longrightarrow \text{GBDT Estimator} \longrightarrow \text{Valuation Card} \longrightarrow \text{PNG Export}$$

---

## 3.5 Workflow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Client
    participant Web as Web Interface (Browser)
    participant Flask as Flask Server (app.py)
    participant Pipe as Serialized Pipeline (joblib)
    participant Canvas as html2canvas Engine

    User->>Web: Select Location & Enter Features (or Click Preset)
    Web->>Flask: POST /predict (Form Data)
    Flask->>Flask: Validate & Sanitize Input Values
    Flask->>Pipe: Pass DataFrame to pipeline.predict()
    Pipe->>Pipe: Execute One-Hot Encoding & Standard Scaling
    Pipe->>Pipe: Gradient Boosting Regression Tree Inference
    Pipe-->>Flask: Return Predicted Rent (BDT ৳)
    Flask->>Flask: Compute ৳/sqft, Spatial Tier & Amenity Premiums
    Flask-->>Web: Render result.html with Valuation Breakdown
    User->>Canvas: Click "Download Summary Card"
    Canvas-->>User: Export High-Resolution PNG Card
```

<center><b>Figure 02: Prediction Workflow Diagram</b></center>

---

## 3.6 Design Philosophy: Transparent and Leakage-Free Valuation

A core design philosophy of the **Home Rent Prediction System** is to ensure that automated valuation is:
1. **100% Leakage-Free:** Data leakage—where information from the test set inadvertently influences preprocessing parameters—is a widespread issue in real estate machine learning. By encapsulating all transformations inside a single Scikit-Learn `Pipeline`, our system guarantees that test-time and production inputs are transformed exclusively using training parameters.
2. **Explainable and Transparent:** Real estate transactions involve substantial financial commitments. Rather than presenting an unexplained number, the platform decomposes the prediction into base location rates, square-foot unit costs, and amenity adjustments.
3. **Frictionless and Accessible:** The interface provides one-click testing presets so that non-technical users can immediately test the application without manual data entry.

---

## 3.7 Development and Quality-Assurance Approach

The project followed a disciplined, iterative software engineering methodology:
- **Modular Component Isolation:** Data generation (`generate_dataset.py`), model training (`train.py`), and web serving (`app.py`) are strictly decoupled into independent modules.
- **Automated Validation:** Form submissions and REST API payloads undergo strict type-checking and boundary enforcement.
- **Cross-Browser Verification:** The UI design system was validated across Google Chrome, Mozilla Firefox, Microsoft Edge, and mobile viewports.
- **Version Control & Documentation:** All code, schemas, and hyperparameters are tracked with clear documentation.

---

# Chapter 04: EXPERIMENTAL RESULT

## 4.1 Introduction

This chapter presents the experimental evaluation and user interface implementation of the **Home Rent Prediction System**. We report the quantitative benchmarking results across four machine learning algorithms, analyze feature importance distributions, and walk through the responsive user interface and REST API endpoints.

---

## 4.2 Overview

The user interface was designed around clarity, simplicity, and speed. The implemented interfaces include:
- **Main Prediction Portal & Hero Section**
- **Property Details Input Form**
- **One-Click Quick-Fill Preset System**
- **Prediction Result & Valuation Breakdown Card**
- **Downloadable PNG Card Generation**
- **Model Performance Analytics Dashboard**
- **RESTful API Endpoint Verification**

---

### 4.2.1 Main Prediction Portal

The landing page welcomes users with an engaging hero section outlining the system's purpose and key statistics (95.64% accuracy, 1,600+ listings, 12 micro-zones).

```
+-----------------------------------------------------------------------------------+
|  🏠 HomeRent Mymensingh        [Home]   [Model Analytics]   [REST API Docs]       |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|    Find Fair, Data-Driven Home Rent in Mymensingh City                            |
|    Powered by Gradient Boosted Machine Learning (95.64% R² Accuracy)              |
|                                                                                   |
|    [ 1,600+ Records ]      [ 12 Micro-Zones ]      [ ৳ 1,815 MAE Precision ]      |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```
<center><b>Figure 03: Main Prediction Interface & Hero Section</b></center>

**Functionality:**
- Introduces users to the platform's automated valuation capabilities.
- Displays verified accuracy metrics ($R^2$ Score, MAE) directly to establish credibility.
- Provides navigation to the prediction engine, model analytics, and API documentation.

---

### 4.2.2 Property Specification & Input Controls

The input form allows users to enter precise physical dimensions, structural configurations, and amenities.

```
+-----------------------------------------------------------------------------------+
|  Property Details Form                                                            |
|                                                                                   |
|  Location: [ Charpara                  ▼ ]   Property Type: [ Apartment        ▼ ]|
|  House Size (sqft): [ 1250               ]   Bedrooms:      [ 3                ▼ ]|
|  Bathrooms:         [ 2                ▼ ]   Floor Level:   [ 4th Floor        ▼ ]|
|  Total Floors:      [ 7 Stories        ▼ ]   Building Age:  [ 3 Years            ]|
|                                                                                   |
|  Amenities:                                                                       |
|  [✓] Fully Furnished        [✓] Parking Space        [✓] Balcony Access           |
|                                                                                   |
|  [ ⚡ Calculate Estimated Rent ]                                                  |
+-----------------------------------------------------------------------------------+
```
<center><b>Figure 04: Property Specification Form and Input Controls</b></center>

**Functionality:**
- Dropdowns for selecting from twelve Mymensingh neighborhoods.
- Numerical inputs for square footage, bedroom/bathroom counts, and building age.
- Toggle switches for furnishing, parking, and balcony amenities.

---

### 4.2.3 One-Click Quick-Fill Presets

To enable instant demonstration and testing without manual typing, three typical resident profiles are available as one-click presets:

```
+-----------------------------------------------------------------------------------+
|  ⚡ Quick Demonstration Presets:                                                  |
|                                                                                   |
|  [ 🎓 Bachelor Pad (Maskanda) ]   [ 👨‍👩‍👧 Family Flat (Charpara) ]   [ 🌟 Luxury Duplex (Kachijhuli) ]|
|  (1 Bed, 1 Bath, 450 sqft)        (3 Bed, 2 Bath, 1250 sqft)      (4 Bed, 4 Bath, 2600 sqft)      |
+-----------------------------------------------------------------------------------+
```
<center><b>Figure 05: Quick-Fill Preset Selection Interface</b></center>

**Functionality:**
- **Bachelor Pad:** Fills Maskanda, 450 sqft, 1 Bed, 1 Bath, unfurnished.
- **Family Flat:** Fills Charpara, 1,250 sqft, 3 Bed, 2 Bath, furnished, parking.
- **Luxury Duplex:** Fills Kachijhuli, 2,600 sqft, 4 Bed, 4 Bath, fully furnished, parking, balcony.

---

### 4.2.4 Rent Valuation Result & Breakdown Card

Upon submission, the system displays an interactive valuation card with a complete cost breakdown.

```
+-----------------------------------------------------------------------------------+
|  🎯 Official Valuation Certificate                                                |
|                                                                                   |
|  ESTIMATED MONTHLY RENT:                                                          |
|  ৳ 23,500 BDT / month                                                             |
|                                                                                   |
|  Valuation Breakdown:                                                             |
|  • Location Tier: Charpara (Premium Commercial/Medical Hub)                       |
|  • Unit Rate: ৳ 18.80 per sqft                                                    |
|  • Layout: 3 Bedrooms | 2 Bathrooms | 1,250 sqft                                  |
|  • Amenities: Furnished (+৳ 2,500) | Parking (+৳ 1,200) | Balcony (+৳ 500)        |
|  • Model Engine: Gradient Boosting Regressor (R² = 95.64%)                        |
|                                                                                   |
|  [ 📥 Download Summary Card (PNG) ]          [ 🔄 Calculate Another Property ]    |
+-----------------------------------------------------------------------------------+
```
<center><b>Figure 06: Prediction Result & Valuation Breakdown Card</b></center>

**Functionality:**
- Highlights the estimated monthly rent in Bangladeshi Taka.
- Computes the derived rate per square foot (৳/sqft).
- Itemizes the marginal contribution of furnishing, parking, and balcony provisions.

---

### 4.2.5 Dynamic Summary Card PNG Export

Users can download the valuation card as a high-resolution PNG image for offline documentation, sharing with landlords, or viva presentations.

```
+-----------------------------------------------------------------------------------+
|  +-------------------------------------------------------------+                  |
|  |  🏠 Mymensingh Home Rent Valuation Certificate              |                  |
|  |  Date: September 14, 2026 | ID: #MYM-2026-8C06              |                  |
|  |                                                             |                  |
|  |  Estimated Rent: ৳ 23,500 / month                           |                  |
|  |  Property: 1,250 sqft Apartment in Charpara                 |                  |
|  |  Specification: 3 Beds, 2 Baths, Floor 4/7                  |                  |
|  |  Amenities: Furnished, Parking, Balcony                     |                  |
|  |  Algorithm: Gradient Boosting Regressor (R² = 0.9564)       |                  |
|  +-------------------------------------------------------------+                  |
|                                                                                   |
|  [ Download Successful: rent_valuation_charpara.png ]                             |
+-----------------------------------------------------------------------------------+
```
<center><b>Figure 07: Downloadable Rent Summary Card (PNG Export)</b></center>

**Functionality:**
- Utilizes `html2canvas` to render the DOM element directly into an image.
- Creates an official, verifiable record of the property's estimated fair market rent.

---

### 4.2.6 Model Performance & Comparative Evaluation

Four machine learning regression models were trained on 1,280 samples and evaluated on 320 unseen test samples using standard statistical metrics: Mean Absolute Error ($MAE$), Mean Squared Error ($MSE$), Root Mean Squared Error ($RMSE$), and Coefficient of Determination ($R^2$).

### Table – 4.2.1: Comprehensive ML Model Performance Comparison Matrix

| Algorithmic Paradigm | Model Name | MAE (৳) | MSE | RMSE (৳) | $R^2$ Score | Accuracy (%) | Status |
|---|---|---|---|---|---|---|---|
| **Sequential Boosting** | **Gradient Boosting** | **৳ 1,815.49** | **6,007,959.77** | **৳ 2,451.11** | **0.9564** | **95.64%** | 🏆 **Best Model** |
| **Parametric Linear** | Linear Regression | ৳ 2,104.03 | 7,210,686.20 | ৳ 2,685.27 | 0.9477 | 94.77% | Competitive |
| **Bagging Ensemble** | Random Forest | ৳ 2,395.28 | 10,798,369.95 | ৳ 3,286.09 | 0.9216 | 92.16% | Robust |
| **Single Decision Tree**| Decision Tree (CART) | ৳ 3,392.29 | 21,551,928.05 | ৳ 4,642.41 | 0.8436 | 84.36% | Baseline |

```
    Model Comparison (R² Score & RMSE):
    
    Gradient Boosting [████████████████████] R²: 0.9564  |  RMSE: ৳ 2,451.11
    Linear Regression [██████████████████░░] R²: 0.9477  |  RMSE: ৳ 2,685.27
    Random Forest     [████████████████░░░░] R²: 0.9216  |  RMSE: ৳ 3,286.09
    Decision Tree     [█████████████░░░░░░░] R²: 0.8436  |  RMSE: ৳ 4,642.41
```
<center><b>Figure 08: Model Comparison & Actual vs. Predicted Regression Plots</b></center>

The **Gradient Boosting Regressor** achieved superior accuracy across all metrics, delivering the lowest mean error (৳ 1,815.49) and explaining 95.64% of total variance in residential rent.

---

### 4.2.7 Feature Importance & Correlation Analysis

Feature importance decomposition was extracted from the trained Gradient Boosting model. Physical floor area (`house_size`) accounts for over 75% of split decisions, followed by furnishing status, bedroom count, building age, and neighborhood tier.

### Table – 4.2.2: Top 10 Most Influential Features Ranked by GBDT Weight

| Rank | Feature Name | Attribute Type | Importance Weight | Cumulative Contribution |
|---|---|---|---|---|
| **1** | `house_size` (sqft) | Numerical (Continuous) | **0.7542 (75.42%)** | 75.42% |
| **2** | `furnished_No` | Categorical (One-Hot) | **0.0675 (6.75%)** | 82.17% |
| **3** | `furnished_Yes` | Categorical (One-Hot) | **0.0487 (4.87%)** | 87.04% |
| **4** | `bedrooms` | Numerical (Discrete) | **0.0373 (3.73%)** | 90.77% |
| **5** | `age` (building years) | Numerical (Continuous) | **0.0156 (1.56%)** | 92.33% |
| **6** | `location_Charpara` | Categorical (One-Hot) | **0.0136 (1.36%)** | 93.69% |
| **7** | `location_Kachijhuli` | Categorical (One-Hot) | **0.0117 (1.17%)** | 94.86% |
| **8** | `property_type_Duplex` | Categorical (One-Hot) | **0.0078 (0.78%)** | 95.64% |
| **9** | `bathrooms` | Numerical (Discrete) | **0.0071 (0.71%)** | 96.35% |
| **10**| `floor` level | Numerical (Discrete) | **0.0059 (0.59%)** | 96.94% |

```
    Top Feature Importances (GBDT Gain Decomposition):
    
    house_size         [████████████████████████████████████] 75.42%
    furnished_No       [███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 6.75%
    furnished_Yes      [██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 4.87%
    bedrooms           [█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 3.73%
    age                [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 1.56%
    location_Charpara  [░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 1.36%
    location_Kachijhuli[░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 1.17%
```
<center><b>Figure 09: Feature Importance Bar Chart & Correlation Heatmap</b></center>

---

### 4.2.8 RESTful API Interface & Validation

The system exposes a production-ready JSON endpoint (`POST /api/predict`) enabling programmatic access for mobile applications or third-party platforms.

```json
// Example POST /api/predict Request:
{
    "location": "Charpara",
    "property_type": "Apartment",
    "bedrooms": 3,
    "bathrooms": 2,
    "house_size": 1250,
    "floor": 4,
    "total_floors": 7,
    "furnished": "Yes",
    "parking": "Yes",
    "balcony": "Yes",
    "age": 3
}

// Example JSON Response:
{
    "status": "success",
    "currency": "BDT (৳)",
    "predicted_rent": 23500,
    "formatted_rent": "৳ 23,500",
    "model_used": "Gradient Boosting",
    "model_r2_score": 0.9564
}
```
<center><b>Figure 10: RESTful API Execution Interface and JSON Response</b></center>

---

## 4.3 Functional Test Results

To ensure that the application operates reliably across all intended user journeys, comprehensive functional testing was conducted. All ten functional test cases passed successfully.

### Table – 4.3.1: Functional Test Results

| Test ID | Functionality | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| **T01** | Landing Page Access | Web application loads with responsive navbar, hero section, and form | Rendered cleanly across desktop and mobile | **Pass** |
| **T02** | Form Input Handling | Form accepts valid property parameters and micro-zone selections | Inputs correctly captured and parsed | **Pass** |
| **T03** | Input Boundary Validation | System rejects out-of-range inputs (e.g. house size < 200 sqft) | Validation error displayed to user | **Pass** |
| **T04** | Quick-Fill Presets | Clicking Bachelor/Family/Luxury populates all form fields instantly | All 10 fields filled with intended preset values | **Pass** |
| **T05** | ML Pipeline Inference | Serialized pipeline executes one-hot encoding, scaling, and GBDT prediction | Monthly rent calculated in sub-50ms | **Pass** |
| **T06** | Valuation Card Display | Prediction result rendered with formatted currency and cost breakdown | Result card rendered with ৳/sqft and metrics | **Pass** |
| **T07** | PNG Summary Card Download | Clicking download button triggers `html2canvas` to export image | High-resolution PNG downloaded to client device | **Pass** |
| **T08** | Model Analytics Route | `/model-info` displays comparison table, $R^2$ scores, and graph images | All 5 charts and metrics rendered accurately | **Pass** |
| **T09** | REST API Success (`/api/predict`) | Valid JSON payload returns 200 OK with predicted rent and metadata | JSON response matches schema with accurate rent | **Pass** |
| **T10** | REST API Error Handling | Malformed JSON or missing fields return 400 Bad Request with error message | Proper error message returned with 400 status | **Pass** |

---

# Chapter 05: CONCLUSION

## 5.1 Introduction

This chapter concludes the development and evaluation of the **Home Rent Prediction System**, an end-to-end Machine Learning web application designed for residential rental valuation in Mymensingh City. It summarizes the overall project achievements, evaluates the fulfillment of research objectives, addresses operational limitations, and outlines directions for future work.

---

## 5.2 Summary of the Developed System

The **Home Rent Prediction System** was developed to provide an objective, data-driven alternative to the informal, opaque, and broker-dominated residential rental market in Mymensingh, Bangladesh. The system enables prospective tenants and landlords to calculate fair market rental valuations based on multi-dimensional property specifications.

The implemented platform combines realistic domain modeling, a leakage-free Scikit-Learn preprocessing pipeline, multi-algorithm benchmarking, model serialization, and full-stack web deployment. Across four candidate regression paradigms, the **Gradient Boosting Regressor** achieved superior accuracy, attaining an **$R^2$ Score of 0.9564 (95.64% accuracy)**, a **Mean Absolute Error (MAE) of ৳ 1,815.49**, and a **Root Mean Squared Error (RMSE) of ৳ 2,451.11**.

The trained model is deployed via a production-ready Flask web application featuring a modern glassmorphic interface, one-click demonstration presets, dynamic client-side PNG summary card generation (`html2canvas`), and an enterprise RESTful API endpoint (`POST /api/predict`).

---

## 5.3 Achievement of Project Objectives

The developed system successfully satisfies all primary and secondary engineering objectives established for the project:

### 5.3.1 Full-Stack Automated Rent Valuation Portal
Developed and deployed an end-to-end web application enabling users to calculate monthly residential rent without manual broker intervention.

### 5.3.2 Multi-Zone Geographic Domain Modeling
Calibrated rental valuation across twelve distinct micro-zones in Mymensingh City, capturing localized spatial price differentials.

### 5.3.3 Leakage-Free End-to-End ML Pipeline
Constructed a Scikit-Learn `Pipeline` bundling `ColumnTransformer` (with `OneHotEncoder` and `StandardScaler`) with the regression estimator, ensuring complete consistency between training and inference.

### 5.3.4 Rigorous Algorithmic Benchmarking
Trained and compared four distinct regression paradigms (OLS Linear Regression, Decision Tree, Random Forest, and Gradient Boosting), validating that sequential boosting outperforms other models on tabular real estate data.

### 5.3.5 Context-Aware Multi-Feature Valuation
Incorporated 10 property features—spanning square footage, room configurations, floor level, building age, furnishing, parking, and balcony—to model non-linear price interactions.

### 5.3.6 Interactive Modern Glassmorphic Web Interface
Designed a responsive user interface utilizing modern CSS3 tokens, glassmorphic cards, and clear typography.

### 5.3.7 Instant Test Presets and Downloadable Cards
Implemented one-click persona presets (Bachelor, Family, Luxury) and client-side PNG export via `html2canvas`.

### 5.3.8 Production RESTful API Integration
Engineered an enterprise-grade JSON endpoint (`POST /api/predict`) with schema validation and error handling for external integration.

### 5.3.9 Mitigation of Brokerage Rent-Seeking & Asymmetry
Provided an objective, open-access pricing benchmark that empowers tenants to negotiate fairly and assists landlords in avoiding costly vacancy periods.

---

## 5.4 Limitations of the Current System

Although the system demonstrates high predictive accuracy and operational reliability, several limitations remain:

### 5.4.1 Calibrated Synthetic Data Foundations
Because Bangladesh lacks an official Multiple Listing Service (MLS) or public rental registry, the training dataset was synthesized based on empirical market survey rules rather than centralized administrative records. While representative, it may not capture unrecorded micro-market anomalies.

### 5.4.2 Static Micro-Zone Granularity vs Real-Time GPS
Locations are currently categorized into twelve discrete neighborhood zones. The system does not yet incorporate continuous GPS coordinates or Euclidean distance measurements to specific landmarks (e.g., exact walking distance to MMCH or BAU gates).

### 5.4.3 Exclusion of Interior Aesthetic Computer Vision
Valuations are derived from structured numerical and categorical features. Visual factors—such as interior wall finish, natural lighting, and architectural aesthetics—are not yet evaluated through image recognition models.

### 5.4.4 Macroeconomic Volatility and Utility Inflation
The model predicts base residential rent and does not dynamically adjust for sudden utility tariff hikes, municipal tax adjustments, or seasonal inflation spikes.

---

## 5.5 Future Scope

Future iterations of the project can build upon the established foundation in several directions:
- **Continuous GIS & Proximity Mapping:** Integrating Google Maps API or OpenStreetMap to calculate exact walking and transit distances to major employers, educational institutions, and healthcare centers.
- **Multimodal Deep Learning (Computer Vision):** Incorporating a Convolutional Neural Network (CNN) or Vision Transformer (ViT) to analyze uploaded interior photos and generate an aesthetic quality score as an additional model feature.
- **Verified Landlord & Tenant Portal:** Expanding the web application to support authenticated landlord accounts, listing verification, tenant reviews, and digital lease agreement generation.
- **Native Cross-Platform Mobile Application:** Developing native iOS and Android apps using React Native or Flutter, communicating with the existing Flask REST API.
- **Automated Continuous Retraining (MLOps):** Implementing an automated MLOps pipeline to periodically retrain the model as new crowdsourced rental data is contributed by verified users.

---

## 5.6 Conclusion

Our project demonstrates how Machine Learning and modern web engineering can bring transparency, efficiency, and objectivity to residential rental markets in emerging secondary urban centers. By combining localized domain modeling, an integrated Scikit-Learn preprocessing pipeline, Gradient Boosted Decision Trees, and a responsive Flask web application, the **Home Rent Prediction System** replaces speculation and brokerage exploitation with verifiable, data-driven valuations.

The developed system satisfies all established engineering objectives, provides a reliable tool for prospective tenants and landlords in Mymensingh, and establishes a replicable architectural blueprint for automated real estate valuation across developing urban economies.

---

# REFERENCES

[1] S. Rosen, "Hedonic Prices and Implicit Markets: Product Differentiation in Pure Competition," *Journal of Political Economy*, vol. 82, no. 1, pp. 34–55, 1974.

[2] P.-F. Pai and W.-C. Wang, "Using Machine Learning Models for Real Estate Price Prediction," *International Journal of Computer and Information Engineering*, vol. 14, no. 8, pp. 270–275, 2020.

[3] L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001.

[4] J. H. Friedman, "Greedy Function Approximation: A Gradient Boosting Machine," *The Annals of Statistics*, vol. 29, no. 5, pp. 1189–1232, 2001.

[5] L. Grinsztajn, E. Oyallon, and G. Varoquaux, "Why tree-based models still outperform deep learning on tabular data," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 35, pp. 507–520, 2022.

[6] M. M. Rahman and M. A. Hossain, "Machine Learning-Based House Rent Prediction in Urban Bangladesh: A Comparative Study," *Journal of Engineering and Applied Sciences*, vol. 16, no. 4, pp. 112–119, 2021.

[7] F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011.

[8] Pallets Projects, "Flask Documentation (v3.0.x)," [Online]. Available: https://flask.palletsprojects.com/. Accessed: Aug. 2026.
