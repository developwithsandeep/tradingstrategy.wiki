# Indicators
## Movement Indicators : Represents speed and mangnitude of price movements for underlying asset
### RSI(Relative Strength Index) : Used to measure the speed and mangnitude of price movements for assets to evaluate overbougth or oversold conditions in the price. It is canculated on range and typically it is 14. It considers historical pricing points for the asset for range to calculate the RSI.
1. Choose the time period to consider
2. Calculate average gain and average loss
     Average Gain = sum of gains over N period / N
     Average Loss = Sum of losses over N period / N
3. Relative Strength = Average Gain/Average Loss 
4. RSI = 100 - (100/(1+RS))
RSI ranges between 0 to 100. 
RSI > 70 = Overbougth
RSI < 30 = Oversold
50 <= RSI <=70 = Strong Bullish trend
30<= RSI <=50 = Moderate Bullish trend
70 >= RSI >=50 = Moderate Bearish trend
50>= RSI >=30 = Strong Bearish trend
If RSI is above 70, the probability of uptrend is less so long positions can be squared off.


  
