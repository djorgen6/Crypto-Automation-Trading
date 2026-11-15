# 🪙 Crypto Bot Project

An automated cryptocurrency trading project using the Coinbase API and AWS to schedule and execute cryptocurrency buy and sell orders.

## About the Project

I worked on this project to explore cryptocurrency trading automation and gain experience working with APIs and AWS cloud services.

The system connects a Coinbase account to AWS using API keys and allows users to customize variables such as the cryptocurrency being traded, purchase and selling amounts, and how frequently the automation runs.

The goal is to automate parts of the trading process by allowing the system to execute orders based on configured conditions rather than requiring manual trades.

## Technologies Used

- **Python** – Trading logic and API integration.
- **Coinbase Advanced Trade API** – Account connectivity and trade execution.
- **AWS Lambda** – Runs the automated trading functions.
- **Amazon EventBridge** – Schedules when trading functions execute.
- **Amazon CloudWatch** – Monitoring and execution logs.

## How It Works

**Step 1: Connecting Coinbase to AWS**

Coinbase API keys are used to connect an account with the AWS environment. The trading function allows variables such as cryptocurrency, purchase amount, and selling amount to be configured.

<img width="1389" height="772" alt="Screenshot (766)" src="https://github.com/user-attachments/assets/f643ee8f-1985-4c10-a311-c82531afcbb4" />

**Step 2: Configuring Automated Execution**

AWS EventBridge is used to schedule when the trading functions run. Depending on the configured conditions and schedule, the system can check market prices and submit buy or sell orders.

<img width="1896" height="739" alt="Screenshot (767)" src="https://github.com/user-attachments/assets/506092de-abfb-4f72-94ea-19352cc1da5e" />

**Step 3: Viewing Transactions**

Once the AWS function executes and submits an order, the transaction can be viewed by navigating to the Orders section of the connected Coinbase account.

<img width="1920" height="767" alt="Screenshot (768)" src="https://github.com/user-attachments/assets/82ce7a90-2dc8-4881-ac67-0d0cdf36080f" />

## Original Tutorial & Credit

This project was based on a tutorial series created by **Rhett Reisman**. I followed his walkthrough to learn how to configure and implement the trading automation using Coinbase and AWS.

The original concept and project belong to their respective creator. My purpose in showcasing this project is to document my implementation experience and highlight the technologies and processes involved.

- [@rhettreisman](https://www.youtube.com/watch?v=OIcZjOlEYKw&list=PL-p_L_HbK7jX-gaykD-E8mTN2X4Yxc4Rd&index=5)
- [@rhettre](https://github.com/rhettre/coinbase-advancedtrade-python)

## Purpose & Takeaways

This project gave me practical experience with API integration, AWS cloud infrastructure, serverless computing, and scheduled automation.

It was a good opportunity to see how different cloud services can work together to automate tasks and interact with external platforms.

**Note:** Automated trading does not guarantee profits. Cryptocurrency markets are volatile, and actual results depend on market conditions, trading fees, execution, and the configured strategy.

---

**Developed by Daniel Jorgensen**
