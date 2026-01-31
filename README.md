# Assg-Mashup


Data Generation using Modelling and Simulation for Machine Learning
1. Problem Statement

The objective of this assignment is to demonstrate how modelling and simulation tools can be used to generate synthetic datasets for machine learning. The task involves selecting a suitable simulator, exploring its parameters, generating simulation-based data, and evaluating multiple machine learning models to identify the best-performing one.

This project presents a complete pipeline starting from simulation-based data generation to machine learning model evaluation.

2. Simulation Tool Selection
Selected Simulator: Pendulum-v1 (Gymnasium)

The Pendulum-v1 environment from the Gymnasium library was selected because it provides:

Continuous state and action spaces

Physics-based system dynamics

A non-constant and meaningful reward signal

Suitability for supervised regression models

The simulator models a pendulum where torque is applied to keep it balanced in an upright position.

3. Simulator Installation and Exploration

The simulator was installed and executed in Google Colab using the Gymnasium library.

pip install gymnasium

Observation Space
Parameter	Description	Range
cos(θ)	Cosine of pendulum angle	[-1, 1]
sin(θ)	Sine of pendulum angle	[-1, 1]
θ̇	Angular velocity	[-8, 8]
Action Space
Parameter	Description	Range
Torque	Applied torque	[-2, 2]
Output Variable

Reward: Continuous value computed based on angle deviation, angular velocity, and applied torque.

4. Parameter Bounds

The lower and upper bounds of the simulator parameters were identified from the observation and action spaces.

Variable	Lower Bound	Upper Bound
cos(θ)	-1	1
sin(θ)	-1	1
θ̇	-8	8
Torque	-2	2
5. Data Generation Methodology

The dataset was generated using repeated simulation runs. For each run:

The environment was reset

A random torque value was sampled within valid bounds

One simulation step was executed

The resulting reward was recorded

A total of 3000 simulation samples were generated.

Input Features (X)

cos(θ)

sin(θ)

angular velocity (θ̇)

applied torque

Target Variable (y)

Reward

This formulation ensures sufficient variability and allows meaningful supervised learning.

6. Dataset Description

The generated dataset consists of 3000 samples, each containing four input features and one output variable. The dataset was divided into:

80% training data

20% testing data

Feature scaling was applied using StandardScaler to improve model performance.

7. Machine Learning Models Used

The following regression models were trained and evaluated:

Linear Regression

Ridge Regression

Decision Tree Regressor

Random Forest Regressor

Gradient Boosting Regressor

8. Evaluation Metrics

The models were evaluated using:

R² Score

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

These metrics were chosen to evaluate both accuracy and robustness.

9. Results and Model Comparison
<img width="484" height="242" alt="image" src="https://github.com/user-attachments/assets/f7e73e4c-4039-4ef6-b2e7-c9aaf4f50344" />


10. Result Visualization

The following graphs were generated and should be pasted directly below this section in the README file:

<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/a3d1ebd2-36a5-48cb-a71e-0de450f139bb" />


These visualizations help in understanding model performance and feature contributions.

11. Key Observations

Simulation-based data can effectively replace real-world data when properly generated.

Continuous reward signals enable meaningful regression analysis.

Tree-based ensemble models outperform linear models on nonlinear physical systems.

12. Conclusion

This assignment successfully demonstrates the use of modelling and simulation for data generation in machine learning. By carefully selecting the simulator, defining parameter bounds, and generating sufficient simulation data, accurate predictive models were obtained.
