# AeroTwin – Physics-Informed AI Based Turbine Digital Twin

## 1. Project Overview

AeroTwin is a Physics-Informed AI Based Turbine Digital Twin project designed to analyze gas turbine operating conditions, predict Turbine After Temperature (TAT), and support intelligent turbine performance monitoring.

The project aims to combine real-world turbine sensor data, machine learning, neural networks, physics-informed constraints, and digital twin concepts to develop an intelligent predictive framework for gas turbine systems.

The primary focus is to understand turbine operating behavior, identify important sensor parameters, develop reliable temperature prediction models, and progressively integrate physical knowledge into the predictive system.

## 2. Problem Statement

Gas turbines operate under complex environmental and mechanical conditions. Their performance is influenced by multiple parameters, including ambient temperature, pressure, humidity, compressor conditions, turbine inlet temperature, and exhaust-related measurements.

Traditional data-driven prediction models may capture statistical relationships but may not fully represent the physical behavior and operating constraints of turbine systems.

AeroTwin aims to address this challenge by developing a predictive framework that combines sensor-based machine learning with physics-informed modeling principles.

## 3. Project Objectives

The major objectives of AeroTwin are:

- Analyze real-world gas turbine operational data.
- Understand relationships between turbine sensor parameters.
- Identify important features influencing Turbine After Temperature.
- Perform data quality assessment and statistical analysis.
- Investigate feature correlation and multicollinearity.
- Evaluate different feature combinations for predictive performance.
- Develop neural network-based temperature prediction models.
- Incorporate relevant physical constraints into the learning process.
- Improve prediction reliability and physical consistency.
- Develop a digital twin framework for turbine performance monitoring.
- Explore future applications in operational analysis and predictive maintenance.

## 4. Dataset Information

The project currently uses a gas turbine sensor dataset containing 36,733 records and 11 columns.

### Dataset Features

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| AP | Ambient Pressure |
| AH | Ambient Humidity |
| AFDP | Air Filter Differential Pressure |
| GTEP | Gas Turbine Exhaust Pressure |
| TIT | Turbine Inlet Temperature |
| TAT | Turbine After Temperature |
| TEY | Turbine Energy Yield |
| CDP | Compressor Discharge Pressure |
| CO | Carbon Monoxide |
| NOX | Nitrogen Oxides |

**Target Variable:** TAT (Turbine After Temperature)

**Total Records:** 36,733

**Total Columns:** 11

The dataset is used for sensor analysis, feature engineering decisions, model development, and performance evaluation.

## 5. Technologies and Tools

- Python
- Google Colab
- GitHub
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Neural Networks
- Machine Learning
- Statistical Analysis
- Data Visualization

## 6. Project Development Workflow

The project is organized into the following development phases.

### Phase 1: Dataset Understanding and Initial Analysis

- Load the gas turbine dataset.
- Understand the dataset structure and sensor parameters.
- Identify the target variable.
- Examine dataset dimensions and data types.
- Perform initial exploratory data analysis.
- Understand the operating conditions represented by the dataset.

### Phase 2: Data Quality and Statistical Analysis

- Check missing values.
- Identify infinite values.
- Calculate descriptive statistics.
- Analyze sensor distributions.
- Investigate unusual observations and potential outliers.
- Compare low-temperature and normal-temperature operating conditions.
- Preserve original observations unless a technically justified data-quality issue is identified.

### Phase 3: Feature Selection and Relationship Analysis

- Calculate Pearson correlation.
- Calculate Spearman correlation.
- Identify important features associated with TAT.
- Generate correlation heatmaps.
- Identify highly correlated sensor combinations.
- Perform Variance Inflation Factor (VIF) analysis.
- Investigate multicollinearity.
- Group sensor parameters according to their engineering roles.

### Phase 4: Feature Availability and Leakage Assessment

- Evaluate whether candidate features are available at prediction time.
- Investigate potential target leakage.
- Assess the suitability of performance-related parameters.
- Evaluate alternative feature groups.
- Avoid permanently removing features without technical justification.

### Phase 5: Feature Group Performance Comparison

Evaluate different sensor combinations using preliminary neural network models.

The following feature groups have been evaluated:

- Group A: Core Process
- Group B: Ambient
- Group C: Process + Ambient
- Group D: Process + Emission
- Group E: Ambient + Emission

TEY is provisionally excluded from these experiments pending prediction-time availability assessment.

### Phase 6: Physics-Informed Neural Network Development

Planned development activities:

- Study relevant gas turbine thermodynamic relationships.
- Identify suitable physical equations and engineering constraints.
- Formulate physics-informed loss components.
- Combine data-driven prediction loss with physical constraint loss.
- Develop and train a physics-informed neural network.
- Evaluate physical consistency alongside predictive accuracy.
- Compare physics-informed and conventional neural network models.

### Phase 7: Model Validation and Optimization

Planned activities:

- Evaluate MAE, RMSE, and R².
- Perform chronological validation where appropriate.
- Compare model performance across operating conditions.
- Investigate prediction errors.
- Tune model architecture and hyperparameters.
- Evaluate model robustness and generalization.
- Compare conventional and physics-informed approaches.

### Phase 8: Digital Twin Framework Development

Planned activities:

- Develop a turbine temperature prediction interface.
- Integrate trained predictive models.
- Enable sensor-based input and prediction.
- Visualize actual and predicted turbine parameters.
- Monitor prediction errors.
- Explore operating-condition analysis.
- Develop a framework for future digital twin integration.

### Phase 9: Visualization and Reporting

Planned activities:

- Develop performance dashboards.
- Visualize sensor relationships.
- Display actual versus predicted TAT.
- Track model evaluation metrics.
- Present operating-condition insights.
- Prepare technical documentation and project reports.

## 7. Completed Development Progress

The following activities have been completed in the current development notebook:

- Real gas turbine dataset loaded and analyzed.
- Dataset dimensions and sensor columns verified.
- Low versus normal temperature comparison performed.
- Detailed sensor statistical analysis completed.
- Missing and infinite values checked.
- Potential outliers investigated.
- Pearson and Spearman feature correlation analysis performed.
- Feature selection analysis completed.
- Correlation heatmap generated.
- Multicollinearity investigated using VIF.
- Sensor feature groups established.
- Feature availability assessment performed.
- Potential target leakage considerations documented.
- Five candidate feature groups evaluated using a preliminary neural network baseline.

## 8. Preliminary Model Performance

The preliminary neural network comparison produced the following results:

| Feature Group | MAE | RMSE | R² |
|---|---:|---:|---:|
| Process + Emission | 0.5770 | 0.9871 | 0.9795 |
| Process + Ambient | 0.8155 | 1.2690 | 0.9661 |
| Core Process | 0.8167 | 1.2953 | 0.9646 |
| Ambient + Emission | 3.3738 | 4.8417 | 0.5058 |
| Ambient | 4.8141 | 6.4018 | 0.1361 |

The Process + Emission feature group achieved the lowest test RMSE among the evaluated candidates.

These results represent preliminary data-driven baseline performance. They do not yet establish physics-informed model performance or prove generalization to future operating periods.

## 9. Current Best Candidate Feature Group

**Process + Emission**

Selected features:

- AFDP
- GTEP
- TIT
- CDP
- CO
- NOX

Preliminary evaluation:

- MAE: 0.5770
- RMSE: 0.9871
- R² Score: 0.9795

This feature group will be considered for further investigation and validation.

## 10. Expected Final Outcome

The expected outcome is an intelligent gas turbine digital twin framework capable of:

- Predicting Turbine After Temperature using sensor measurements.
- Learning relationships between turbine operating parameters.
- Incorporating relevant physical constraints.
- Providing physically consistent predictive insights.
- Supporting turbine performance analysis.
- Visualizing actual and predicted operating conditions.
- Establishing a foundation for intelligent monitoring and predictive maintenance applications.

## 11. Repository Structure

The repository will progressively include:

```text
AeroTwin/
│
├── AeroTwin.ipynb
├── README.md
├── data/
├── results/
├── documentation/
├── models/
└── requirements.txt
```

Additional folders and files will be introduced as the project develops.

## 12. Project Status

**Status: Under Active Development**

Current development is focused on real turbine dataset analysis, feature group evaluation, and preliminary neural network modeling.

Physics-informed loss development, model validation, digital twin integration, and visualization are planned future stages.

## 13. Development and Version Control

The project is developed using Google Colab and maintained through GitHub.

GitHub commits are used to document daily development activities, code changes, experiments, and improvements.

Each commit should represent genuine work completed during the corresponding development session.

## 14. Future Scope

Future development may include:

- Advanced physics-informed neural network architectures.
- Thermodynamic constraint integration.
- Real-time sensor data integration.
- Predictive maintenance capabilities.
- Turbine operational anomaly detection.
- Advanced performance monitoring.
- Interactive digital twin dashboards.
- Deployment and model monitoring.

---

AeroTwin – Combining Artificial Intelligence, Physics-Informed Learning, and Gas Turbine Digital Twin Technology.
