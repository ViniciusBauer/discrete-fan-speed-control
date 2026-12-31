# Discrete Fan Speed Control

## Overview

This project focuses on the develpoment and implementation of a discrete fan speed control system using a microcontroller.

The project explores the design of PI and PID controllers, combining system identification, mathematical modeling, simulation and embedded software implementation.

## System Identification

The fan plant was experimentally identified using a step input with a sampling time of 100 ms.

The resulting transfer function was discretized using the Zero-Order Hold (ZOH) method.

## Controller Design

Two discrete controllers were developed:

- Proportional-Integral (PI)
- Proportional-Integral-Derivative (PID)

The controllers were evaluated based on their dynamic response and performance.

## Embedded Implementation

The control algorithms were implemented in C, using discrete difference equations.

## Validation and Simulation

The system was modeled and validated using MATLAB and Simulink.

The simulations allowed a comparison between the model obtained with SISOTOOL and the code-based implementation (using code blocks in Simulink), highlighting the compatibility between the control effort and the established reference.

## Repository Structure

- `firmware/` : Embedded C implementation. 
- `matlab/` : MATLAB scripts. 
- `simulink/` : Simulation models.
- `data/` : Supporting data and convesion tables.
- `docs/` : Project documentation.

## Documentation

Additional project documentation can be found in the `docs/` directory.