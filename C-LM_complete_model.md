# Complete C-LM Model

This document presents the complete formulation of the carbon-constrained loadability margin (C-LM) model. For a prescribed proportional load-growth pattern, the model determines the maximum load increase attainable under the AC network equations, operating limits, carbon emission flow (CEF) constraints, and nodal carbon intensity (NCI) caps.

## Model Formulation

The C-LM model is written as

$$
\min -\phi \qquad\text{(1)}
$$

subject to

$$
\theta_{\mathrm{slack}}=0 \qquad\text{(2)}
$$

$$
\begin{aligned}
P_{ij}^{i}-P_{ji}^{i}
&-\left(V_i^2-V_iV_j\cos\theta_{ij}\right)g_{ij} \\
&+V_iV_j\sin\theta_{ij}b_{ij}=0,\quad \forall ij\in\mathcal{E}
\end{aligned}
\qquad\text{(3)}
$$

$$
\begin{aligned}
P_{ij}^{j}-P_{ji}^{j}
&+\left(V_j^2-V_jV_i\cos\theta_{ji}\right)g_{ij} \\
&-V_jV_i\sin\theta_{ji}b_{ij}=0,\quad \forall ij\in\mathcal{E}
\end{aligned}
\qquad\text{(4)}
$$

$$
\begin{aligned}
Q_{ij}^{i}
&+V_i^2(b_{ij}+b_{ij0}) \\
&-V_iV_j\left(\cos\theta_{ij}b_{ij}-\sin\theta_{ij}g_{ij}\right)=0,\quad \forall ij\in\mathcal{E}
\end{aligned}
\qquad\text{(5)}
$$

$$
\begin{aligned}
Q_{ij}^{j}
&-V_j^2(b_{ij}+b_{ij0}) \\
&+V_jV_i\left(\cos\theta_{ji}b_{ij}-\sin\theta_{ji}g_{ij}\right)=0,\quad \forall ij\in\mathcal{E}
\end{aligned}
\qquad\text{(6)}
$$

$$
P_i^G-P_i^L(1+\phi)-\sum_{j\in\mathcal{N}_i}\left(P_{ij}^{i}-P_{ji}^{i}\right)=0,\quad \forall i\in\mathcal{N} \qquad\text{(7)}
$$

$$
Q_i^G-Q_i^L(1+\phi)-\sum_{j\in\mathcal{N}_i}Q_{ij}^{i}=0,\quad \forall i\in\mathcal{N} \qquad\text{(8)}
$$

$$
\begin{aligned}
W_i\left(P_i^G+\sum_{j\in\mathcal{N}_i}P_{ji}^{i}\right)
-P_i^G w_i^G
-\sum_{j\in\mathcal{N}_i}P_{ji}^{i}W_j=0,\quad \forall i\in\mathcal{N}
\end{aligned}
\qquad\text{(9)}
$$

$$
W_i\le (1+\rho)\bar w_i,\quad \forall i\in\mathcal{N} \qquad\text{(10)}
$$

$$
\underline P_i^G\le P_i^G\le \overline P_i^G,\quad \forall i\in\mathcal{N} \qquad\text{(11)}
$$

$$
\underline Q_i^G\le Q_i^G\le \overline Q_i^G,\quad \forall i\in\mathcal{N} \qquad\text{(12)}
$$

$$
\underline V_i\le V_i\le \overline V_i,\quad \forall i\in\mathcal{N} \qquad\text{(13)}
$$

$$
\underline \theta_i\le \theta_i\le \overline \theta_i,\quad \forall i\in\mathcal{N} \qquad\text{(14)}
$$

$$
\left(P_{ij}^{i}-P_{ji}^{i}\right)^2+\left(Q_{ij}^{i}\right)^2
\le \left(\overline S_{ij}\right)^2,\quad \forall ij\in\mathcal{E} \qquad\text{(15)}
$$

$$
\left(P_{ij}^{j}-P_{ji}^{j}\right)^2+\left(Q_{ij}^{j}\right)^2
\le \left(\overline S_{ij}\right)^2,\quad \forall ij\in\mathcal{E} \qquad\text{(16)}
$$

$$
P_{ij}^{i}\ge0,\quad P_{ji}^{i}\ge0,\quad
P_{ij}^{j}\ge0,\quad P_{ji}^{j}\ge0,\quad \forall ij\in\mathcal{E} \qquad\text{(17)}
$$

$$
P_{ij}^{i}P_{ji}^{i}\le0,\quad \forall ij\in\mathcal{E} \qquad\text{(18)}
$$

$$
P_{ij}^{j}P_{ji}^{j}\le0,\quad \forall ij\in\mathcal{E} \qquad\text{(19)}
$$

## Variable and Parameter Explanations

### Sets and Indices

- $\mathcal{N}$ denotes the set of buses.
- $\mathcal{E}$ denotes the set of branches.
- $\mathcal{N}_i$ denotes the set of neighboring buses connected to bus $i$.
- $ij\in\mathcal{E}$ denotes the branch connecting buses $i$ and $j$.

### Loadability Margin and Voltage Variables

- $\phi$ is the loadability margin parameter that proportionally scales the base active and reactive demands. Its optimal value $\phi^*$ is the C-LM. Therefore, minimizing $-\phi$ in (1) is equivalent to maximizing the attainable load increase.
- $V_i$ is the voltage magnitude at bus $i$.
- $\theta_i$ is the voltage phase angle at bus $i$.
- $\theta_{ij}=\theta_i-\theta_j$ is the voltage angle difference from bus $i$ to bus $j$.
- $\theta_{\mathrm{slack}}$ is the voltage angle of the slack bus, fixed by (2).

### Generation and Load Variables

- $P_i^G$ and $Q_i^G$ are the active and reactive generation outputs at bus $i$.
- $P_i^L$ and $Q_i^L$ are the base active and reactive demands.
- Under proportional load growth, the active and reactive loads become $P_i^L(1+\phi)$ and $Q_i^L(1+\phi)$, respectively.

### Directional Branch-Flow Variables

- $P_{ij}^{i}$ and $P_{ji}^{i}$ are the two opposite directional active-power components at the $i$-end of branch $ij$.
- $P_{ij}^{j}$ and $P_{ji}^{j}$ are the two opposite directional active-power components at the $j$-end of branch $ij$.
- The net terminal active-power flows are represented by $P_{ij}^{i}-P_{ji}^{i}$ at the $i$-end and $P_{ij}^{j}-P_{ji}^{j}$ at the $j$-end.
- $Q_{ij}^{i}$ and $Q_{ij}^{j}$ are the terminal reactive-power flows of branch $ij$ measured at buses $i$ and $j$, respectively.
- Constraints (17)-(19) make the two opposite directional active-power components mutually exclusive. Thus, the CEF balance can collect incoming active-power components from all neighboring buses without pre-identifying upstream buses.

### Branch Parameters and Limits

- $g_{ij}$ is the branch conductance.
- $b_{ij}$ is the branch series susceptance.
- $b_{ij0}$ is the half-line charging susceptance.
- $\overline S_{ij}$ is the apparent-power limit of branch $ij$.

### Carbon Variables and Parameters

- $W_i$ is the nodal carbon intensity (NCI) at bus $i$.
- $w_i^G$ is the carbon emission factor of the generator at bus $i$.
- $\bar w_i$ is the baseline NCI cap at bus $i$.
- $\rho$ is the NCI cap scaling coefficient. Constraint (10) imposes the scaled NCI cap $W_i\le(1+\rho)\bar w_i$.

### Operational Limits

- $\underline P_i^G$ and $\overline P_i^G$ are the lower and upper limits of active generation at bus $i$.
- $\underline Q_i^G$ and $\overline Q_i^G$ are the lower and upper limits of reactive generation at bus $i$.
- $\underline V_i$ and $\overline V_i$ are the lower and upper voltage-magnitude limits at bus $i$.
- $\underline \theta_i$ and $\overline \theta_i$ are the lower and upper voltage-angle limits at bus $i$.

## Compact Interpretation

Equations (3)-(6) represent the AC branch-flow equations with directional active-power decomposition. Equations (7) and (8) impose active and reactive nodal power balance under proportional load growth. Equation (9) gives the CEF balance, which defines the NCI at each bus through local generation and incoming carbon flow. Equation (10) imposes the NCI cap controlled by the scaling coefficient $\rho$. Equations (11)-(16) collect operational limits, and (17)-(19) enforce nonnegative and mutually exclusive directional active-power components for CEF accounting.
