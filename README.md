# Crypto-Automation-Trading
This project involved using Coinbase API Keys and AWS (Lambda, CloudWatch, EventBridge) in order to create an automation that buys and sells crypto coins and currency. Variables such as crypto currency, buy amount, sell amount, and frequency (time of day, rate at which to execute) are all changeable variables that allow this project to showcase it's usefulness in many different ways. This project is based off of a tutorial created by Rhett Reisman and his original YouTube series on this project as well as it's actual GitHub documentation can be found below.

https://www.youtube.com/watch?v=OIcZjOlEYKw&list=PL-p_L_HbK7jX-gaykD-E8mTN2X4Yxc4Rd&index=5
https://github.com/rhettre/coinbase-advancedtrade-python?tab=readme-ov-file

My purpose in creating this post is to in fact show a condensed version of how I implemented this project myself. I in no way take any credit in creating or contributing to this project itself. I merely aim to showcase a few steps of the process that involved setting up this crypto automation trading system.

Step 1:
Using API keys to connect a Coinbase account with AWS, we created a function that allowed for specific variables to be set such as crypto currency as well as buying and selling amount. 

<img width="1389" height="772" alt="Screenshot (766)" src="https://github.com/user-attachments/assets/f643ee8f-1985-4c10-a311-c82531afcbb4" />


Step 2: 
Then we set the frequency at which these requests would occur. These requests could take place every day for example and buy a certain crypto when it fell below market value, and/or sell it again when it rose in price. This would allow anybody to ideally make profit from doing so and letting the automation handle these instances.

<img width="1896" height="739" alt="Screenshot (767)" src="https://github.com/user-attachments/assets/506092de-abfb-4f72-94ea-19352cc1da5e" />


Step 3: 
After the code in AWS was executed, and a buy or sell order was placed, a user was now able to see the transaction that took place within their Coinbase account by navigating over to the 'Orders' tab.

<img width="1920" height="767" alt="Screenshot (768)" src="https://github.com/user-attachments/assets/82ce7a90-2dc8-4881-ac67-0d0cdf36080f" />


Result:
After following the original creator's work on this project, there was now an automated system in place that could buy and sell crypto currency based on what it's current price was as well as what the functions frequency was set at in order to let the bot trade crypto to make a profit.
