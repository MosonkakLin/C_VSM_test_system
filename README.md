# Carbon-Constrained Loadability Margin Test System

## Overview

This repository provides three modified New England 39-bus test cases and supplementary derivations for carbon-constrained loadability margin (C-LM) analysis. For a prescribed proportional load-growth pattern, the C-LM is the maximum load increase attainable under the modeled AC network equations, operating limits, carbon emission flow (CEF) constraints, and nodal carbon intensity (NCI) caps.

The three cases share the same network data, load pattern, operating limits, and NCI caps. Only the emission factors assigned to the generators differ, allowing the influence of generation carbon composition on the restrictiveness of the NCI caps and the resulting C-LM to be isolated.

## Platform and Solver

The numerical studies associated with these test cases were implemented in MATLAB using CasADi and solved by IPOPT. This repository provides the test data and supplementary mathematical derivations.

## Complete Model Formulation

The complete C-LM formulation, including the AC power-flow equations, directional active-power decomposition, CEF balance, NCI cap constraints, operating limits, and variable and parameter definitions, is provided in:

- [Complete C-LM Model](./C-LM_complete_model.md)

## Scenario Description

| Scenario | Case file | Description |
|---|---|---|
| S1 | `case39_high_base.m` | High-carbon base case |
| S2 | `case39_g2_g8_to_gas.m` | Gas-transition case |
| S3 | `case39_g2_g8_to_renewable.m` | Renewable-transition case |

The scenarios differ only in the generator emission-factor assignments. S1 is the high-carbon base case, while S2 and S3 represent gas-transition and renewable-transition carbon compositions, respectively. The electrical model and operating limits remain unchanged across the three scenarios.

## Generator Carbon Emission Factors

| Type index | Generator type | Carbon emission factor (lbs/kWh) |
|---:|---|---:|
| 1 | Coal-fired | 2.26 |
| 2 | Natural gas | 0.97 |
| 3 | Wind power | 1e-6 |
| 4 | Solar power | 1e-6 |

Wind and solar units are modeled as near-zero-emission sources.

## Carbon Data

The field `mpc.carbon` stores the baseline NCI cap at each bus, while `mpc.carbon_wg` stores the generator emission factors. The common NCI cap vector is constructed from the carbon-unconstrained S1 solution and adjusted at selected load buses to obtain spatially heterogeneous limits; generator buses are assigned nonbinding caps. The same cap vector is used in all three scenarios.

## Load Setting

The base active and reactive demands are set to 80% of the original New England 39-bus values and increased proportionally by $(1+\phi)$, preserving the spatial load distribution and nodal power factors. The same base demands and load-growth pattern are used in all three scenarios.

## Mathematical Proof

The expression relating the CEF multiplier to active NCI cap multipliers involves the diagonal power-mixing matrix $\mathbf{D}$ and the CEF transfer matrix $\mathbf{R}^{C}$. Under normal CEF transfer conditions, each retained bus has positive mixed active power, its downstream power transfer does not exceed the available mixed power, and no isolated lossless power-transfer circulation exists. These conditions ensure that $\mathbf{D}$ and $\mathbf{I}-\mathbf{R}^{C}$ are nonsingular.

A complete proof, including the assumptions, spectral-radius argument, and scope of the result, is provided in:

- [Proof of the Nonsingularity of D and I - R^C](./Proof_of_Nonsingularity.md)

## Usage

Add the case files to the MATLAB path and load a scenario using MATPOWER:

```matlab
mpc = loadcase('case39_high_base');
```

Other scenarios can be loaded by replacing the case name:

```matlab
mpc = loadcase('case39_g2_g8_to_gas');
mpc = loadcase('case39_g2_g8_to_renewable');
```

## Notes

- These cases are intended for C-LM evaluation, local sensitivity validation, and controlled scenario comparison.
- The cases are modified from the New England 39-bus system in MATPOWER format.
- The provided carbon profiles are designed for comparative studies and do not represent a real power-system carbon inventory.
- The term "renewable" denotes the near-zero-emission generator representation adopted in these test cases.
