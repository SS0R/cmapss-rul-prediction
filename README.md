# RUL Prediction for Turbofan Engines using LSTM — NASA CMAPSS
LSTM-based remaining useful life prediction for turbofan engines using NASA CMAPSS sensor data

## Overview
This project builds an LSTM neural network to predict the Remaining Useful Life (RUL) of jet turbine engines using NASA's CMAPSS benchmark dataset. The dataset simulates real sensor degradation patterns across multiple engines run to failure under varying operating conditions. LSTMs are well suited for this problem because they capture temporal dependencies in sequential data. This means the model will not only look at the current cycle in isolation but rather the current and previous cycles. While applied here to turbofan engines, this approach generalizes to any system with time series sensor monitoring such as nuclear reactor compnonents, tokamaks, or other systems.

## Dataset
The Commerical Modular Aero-Propulsion System Simulation (CMAPPSS) is a NASA simulation of jet turbofan engines running until they fail. Each engine starts healthy and accumulates damage over time until it crosses a failure threshold. The data includes the following columns:
- **engine_id**: ID number identifying the engine
- **cycle**: The time index, each row is one cycle
- **setting1-setting3**: ID number identifying the engine
- **s1-s21**: Various physical measurements taken from the engine each cycle.

The data also contains the Remaining Useful Life (RUL) dataframe which is a list of every engine RUL at its stopping point. For example, there are 192 rows for engine 1 in the train data. Looking at the RUL dataframe at index 0, we can see there is 112 remaining cycles. This means the engine would fail at 304 cycles (192 + 112).

[CMAPSS Data Download](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)

## Approach
In progress

## Results
In progress
Limitations:
- window size (chose 30 because of literature)
- trained on simulation data


## Requirements
- torch
- pandas

## Usage
Download data, place in data/, and run the notebook.