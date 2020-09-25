Welcome to the East Village Trading Bot Wiki!

Here you will learn how to go from zero to a self-running robot on a web-server. All these steps were done on Windows 10 (version 2004). Most of the steps occur when dealing with the amazon web server. Once you have logged into the server, everything will be in linux commands and will be the same for everyone. If you follow this step by step, exactly, you should be up and running in no time.

To simplify installation, go ahead and register accounts on these four sites. We will be pulling resources from them as we go. 

# Before we start:

* Register account on https://alpaca.markets         -> The exchange we will be trading on. Works with real/paper money
* Register account on https://tradingview.com        -> This used to send alerts to the bot based off market strategies
* Register account on https://aws.amazon.com         -> We will use this to host our bot and keep it running 24/7
* Register account on https://ngrok.io               -> Used to create our static webhook url
* Download FileZilla - https://filezilla-project.org -> Used to easily update our bot in GUI environment 

Bookmark these sites and remember your logins as you may need to revisit these sites in the future. 

Alright, now for the fun part. You are only 15 minutes away from having your own 24/7 stock trading robot.

# Step 1
### Download the [East Village Trading Robot folder](https://github.com/wallacewd/East-village-trading-bot)

# Step 2
### Grab your API keys from Alpaca and place them in config.py
> This works with live or paper trading. I recommend using the paper money api keys
 

