Welcome to the cryptobot wiki!

1- Define the objective in business terms
> The idea is to create a model to predict the behavior of a token in the crypto market. Initially the output will be binary (market down or market up).

2- How will your solution be used?
> Basically our solution is goin to get data from Binance (API), train the model in GCP to train it and finally the the solution will put a order in Binance, all of this will be controlled by a simple interface made with heroku and streamlit.

 
3- What are the current solutions/workarounds (if any)?
> Binance and other exchanges have already their own trading bots, also people trade manually in the exchanges with the tool provided to them (limit, stop loss, take profit, etc).

4- How should you frame this problem (supervised/unsupervised, etc.)?
> Supervised solution

5- How should performance be measured?
> Initially accuracy.

6- What would be the minimum performance needed to reach the business objective?
> The initial benchmark will be 50% of accuracy

7- What are comparable problems? Can you reuse experience or tools?
> This is a common problem and already there are some libraries that we will use to speed up the process such as: python for binance, the sklearn library and tensor flow and keras.

8- Is human expertise available?
> Yes, there are several experts on TA (financial technical analysis) that have public blogs, yootube channels and books.

9- How would you solve the problem manually? (think about pseudocode/rough steps)
> We image the following steps:
> > - Get relevant data (Banance, stock market, others)
> > - Verify and analyze the data
> > - Preprocess the data (deal with time discrepancies, nan, etc)
> > - Feature Engineer
> > - Create model
> > - Train model with historical data points
> > - Optimize model
> > - Deploy model
> > - Create a loop to update the model with new data points and asses metrics (new fit)
> > - Create API
> > - Make a prediction
> > - Put a order in Binance based on the prediction

10- List the assumptions you (or others) have made so far.
> The crypto market works based on the same rules as regular markets
> The crypto market is more transparent than regular markets (is possible to track the movement of any wallet in the blockchain)
> The TA theory is a very studied subjects and is possible to apply their insight to the crypto market
