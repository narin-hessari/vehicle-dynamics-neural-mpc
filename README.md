# Learning-Based Vehicle Dynamics and Predictive Control

Our team trained neural networks for a 3-DOF dual-track vehicle and used them in nonlinear model predictive control (NMPC). Under simulated disturbances, the LSTM controller reduced lateral velocity tracking error by 77% and increased yaw-rate error compared with constrained linear MPC.

![LSTM-based NMPC tracking](figures/lstm_mpc.png)

## Project phases

1. **System analysis.** Explored the three-degree-of-freedom vehicle model in Simulink and analyzed how wheel forces and steering affect its motion.
2. **Data-driven modeling.** Generated simulation data, compared feedforward and recurrent models, and evaluated their predictions on unseen inputs.
3. **Predictive control.** Built a linear MPC baseline, integrated ANN and LSTM predictors into nonlinear MPC, and compared tracking with and without disturbances.

![Simulink data collection model](figures/simulink_data_collection.png)

*The Simulink model generated training sequences by driving the vehicle plant with varying wheel forces and steering inputs.*

## Method

- **Simulation and data.** Generated about 150,000 samples from a Simulink three-degree-of-freedom dual-track vehicle model. Random front and rear wheel forces and steering commands excited the system. A separate chirp input swept through frequencies for evaluation. The models predicted longitudinal velocity, lateral velocity, and yaw rate.
- **System identification.** Compared feedforward neural networks of different depths with simple RNN, GRU, and LSTM models. Tested how many past inputs and outputs to feed into the predictors. Used grid search and Bayesian tuning for the feedforward model and Optuna to explore recurrent model settings.
- **Linear MPC baseline.** Identified an autoregressive model with exogenous inputs (ARX) and converted it to state space. A grid search selected a prediction horizon of 10 steps and a control horizon of 3 steps for the linear controller.
- **Nonlinear MPC.** Used the ANN and LSTM as prediction models in Simulink. Evaluated tracking with bounds on wheel forces, steering, velocities, and yaw rate, both with and without pulse disturbances.

## Results

### Model prediction

The recurrent-model experiments tested lookback windows of **1 to 7 time steps**. In the saved notebook run, the tuned LSTM reached **R² = 0.9999** and **normalized RMSE = 0.0011** for one-step-ahead prediction with past outputs fed back.

![LSTM prediction and simulated plant response for lateral velocity on unseen data](figures/lstm-unseen-lateral-velocity.png)

*LSTM lateral velocity prediction on unseen inputs. The blue curve is the simulated plant response and the red dotted curve is the model prediction. This figure is from the original project report.*

### Closed-loop tracking

Closed-loop tracking RMSE from the original project report. The table compares the same three controller configurations with and without pulse disturbances.

| Scenario | Controller | Longitudinal velocity (m/s) | Lateral velocity (m/s) | Yaw rate (rad/s) |
| --- | --- | ---: | ---: | ---: |
| No disturbance | Constrained linear MPC | 0.0197 | 0.6056 | **0.0519** |
| No disturbance | ANN-based NMPC | **0.0181** | 0.3253 | 0.1413 |
| No disturbance | LSTM-based NMPC | 0.0239 | **0.1442** | 0.1947 |
| Pulse disturbance | Constrained linear MPC | **0.1408** | 0.6057 | **0.0558** |
| Pulse disturbance | ANN-based NMPC | 0.1760 | 0.3260 | 0.1430 |
| Pulse disturbance | LSTM-based NMPC | 0.1691 | **0.1369** | 0.1984 |

Under pulse disturbances, ANN-based NMPC reduced lateral velocity RMSE by **46%** and LSTM-based NMPC reduced it by **77%**, relative to constrained linear MPC. Constrained linear MPC had the lowest yaw-rate error in both scenarios.

| Constrained linear MPC under disturbance | ANN-based NMPC under disturbance |
| --- | --- |
| ![Constrained linear MPC tracking under pulse disturbances](figures/linear_mpc_disturbance.png) | ![ANN-based NMPC tracking under pulse disturbances](figures/ann_mpc_disturbance.png) |

## Contents

- [Modeling notebook](notebooks/vehicle_dynamics_modeling.ipynb) shows selected data preparation, training, tuning, and evaluation cells with saved outputs.
- [Figures](figures/) contains the closed-loop responses and Simulink diagrams.

This is a coursework case study. The notebook is a curated export of the modeling work. It expects `random_input.csv` and `chirp_input.csv` alongside the notebook, and the closed-loop runs require MATLAB/Simulink controller models from the course project. The CSVs and models are external, so the results are presented as historical coursework results.

## Credits

Team coursework project, University of Alberta, 2024. Thanks to Muhammad Haris for his contributions.
