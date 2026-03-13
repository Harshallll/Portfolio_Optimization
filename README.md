# Portfolio_Optimization
The goal of this engine is to move beyond simple "buy and hold" strategies by using statistical modeling to maximize the Sharpe Ratio. By calculating the Efficient Frontier, the project identifies portfolios that offer the highest expected return for a defined level of risk.

Key Features
1. Automated Data Pipeline: Fetches 5+ years of historical data using yfinance.
2. Data Integrity: Implements Adjusted Close price analysis to account for stock splits and dividends, ensuring accurate total return calculations.
3. Risk Modeling: Calculates annualized returns, covariance matrices, and portfolio volatility ($\sigma_p$).
4. Optimization Suite: * Monte Carlo Simulation: Simulates 10,000+ portfolios to visualize the risk-return universe.
5. Maximum Sharpe Ratio (MSR): Identifies the most "efficient" portfolio.
6. Global Minimum Variance (GMV): Finds the allocation with the absolute lowest risk.

 Methodology
 The core of the optimization relies on the Sharpe Ratio formula:
 
 $$S_p = \frac{R_p - R_f}{\sigma_p}$$
 
 Where:
 
 $R_p$ is the expected portfolio return.

 $R_f$ is the risk-free rate.
 
 $\sigma_p$ is the portfolio standard deviation (volatility).
 
 The engine uses scipy.optimize to minimize the negative Sharpe Ratio, effectively finding the peak of the Efficient Frontier.
 
 Tech StackLanguage: Python 3.x
 
 Libraries: pandas, numpy, matplotlib, scipy, yfinance, datetime   


 ![Data_results](https://github.com/user-attachments/assets/a95440c4-dc0f-4444-b30f-906cad93086c)

 <img width="594" height="428" alt="Bar-graph" src="https://github.com/user-attachments/assets/19b29a6b-e977-45fe-af88-4dcf7bda697b" />

 <img width="613" height="470" alt="Plot" src="https://github.com/user-attachments/assets/3f35ac21-3cd1-49ca-8680-28bc4303b903" />


