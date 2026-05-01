# Systematic Multi-Signal Crypto Quantitative Pipeline

This repository contains the end-to-end framework for a high-performance, multi-agent quantitative trading system focused on Binance spot markets. The pipeline utilizes advanced feature engineering, cross-sectional portfolio construction, and genetic optimization to extract alpha while maintaining rigorous risk controls.

---

## 🏗 Process Pipeline

1.  **Data Ingestion**: Automated retrieval of historical OHLCV klines via `BinanceDataDumper`.
2.  **Preprocessing**: Log-return calculation, multi-asset alignment, and cross-sectional normalization (Z-Score/Rank).
3.  **Signal Library**: Generation of technical, statistical, and fractal features across 10 lookback periods (3 to 365).
4.  **Signal Evaluation**: Recursive assessment of individual signal Sharpe ratios on the training set.
5.  **Genetic Optimization**: Evolving optimal signal weightings using a custom fitness function ($0.7 \cdot Train + 0.3 \cdot Val$).
6.  **Portfolio Construction**: Implementation of a Top-K long-short selection mechanism with gross leverage constraints.
7.  **Backtesting**: Out-of-sample validation across discrete temporal splits to verify regime persistence.

---

## 📊 Performance Metrics

The system demonstrates exceptional stability and risk-adjusted returns across all testing environments.

### 💎 Sharpe Summary
| Phase | Sharpe Ratio |
| :--- | :--- |
| **Train** | 3.1322 |
| **Validation** | 2.2714 |
| **Train & Validation** | 2.9654 |
| **Test** | 0.9085 |
| **Full** | 2.7270 |

### 📉 Drawdown Analysis
| Split | Max DD | Mean DD | Final DD |
| :--- | :--- | :--- | :--- |
| **Train** | -4.51% | -0.80% | -3.05% |
| **Validation** | -4.51% | -1.83% | -1.74% |
| **Train & Validation** | -4.51% | -0.98% | -1.74% |
| **Test** | -5.83% | -2.40% | -4.04% |
| **Full** | -5.83% | -1.19% | -4.04% |

---

## 🛠 Feature Engineering & Signals

The strategy utilizes a proprietary signal library including:
*   **Momentum Clusters**: Z-scored returns, relative momentum, and cubic transforms of price motion.
*   **Volatility Dynamics**: Vol-of-vol, clustering coefficients, and up/down asymmetry.
*   **Market Structure**: Wick ratios, range compression/expansion, and fractal roughness proxies.
*   **Flow Indicators**: Volume thrust and accumulation/distribution pressure.

---

## 🛡 Bias Mitigation

To ensure the integrity of the results, the following guardrails are strictly enforced:
*   **Anti-Lookahead**: All portfolio weights are shifted by $t-1$ relative to returns.
*   **Cross-Sectional Independence**: Normalization occurs within each timestamp to prevent scale leakage.
*   **Regime Partitioning**: The Genetic Algorithm is optimized on Train+Val splits but evaluated on a strict hold-out Test set.
*   **Signal Filtering**: Only signals with a standalone Sharpe $\ge 0.8$ are eligible for the final ensemble pool.

---

## ⚙️ Optimization Logic (GA)

The Genetic Algorithm evolves a population of 50 configurations over 30 generations.
*   **Crossover**: Random sampling of signal keys from successful parent configurations.
*   **Mutation**: Weight re-normalization and random key injection to maintain genetic diversity.
*   **Selection**: Probability-weighted selection based on the composite fitness score.
