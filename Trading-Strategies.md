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
If RSI is above 70, the probability of uptrend is less so long positions can be squared off. The direction and slope indicates the merket is bearish or bullish.

### Stochastic Oscillator : This is another movement indicator used to identify trend reversal. 
1. Calculate K which is for a time period typically 14 days but can be set as per need.
    k = ((current close - lowest low in K periods)/(highest high in k periods - lowest low in k periods)) * 100
   IT is represented as K line and it is more sensitive to price movement and values lies between 0 and 100.
2. Calculate D = Simple moving average of K for a time period and typically it is 3. It smoooths out K line and it is called as signal line. Its a smooth view of stochastic oscillator. 
IT is used to potentially identify the trend reversal and overbrought and oversold.
When K or D rises aboce 80 it is overbought and its condition to sell asset.
When L or D is below 20 then it is oversold and is good condition to buy.
Divergence is when stochastic oscilator diagrees with price movement. There are two divergence:
Bullish Divergence : When price movement is lower low but SO is higher low. Means price movement going down with slow pace and it can be a bullish reversal.
Bearish Divergence: When Price movement is higher high but SO is lower high suggesting the upward trend is slowing down and it can be bearish.
 
## Volume Indicator: Volume indicators represents trend or reversal of trend in the market. High volumes of trading suggest many traders are entering or exiting the market. This is coupled with high liquidity in the market. 
### On Balance Volume (OBV) Indicator: 
 1. if current days closing price > previous days closing price 
     OBV = previous day OBV + current days trading volume  
 2. if current days closing price = previous days closing price 
     OBV = previous day OBV + 0
 3. if current days closing price < previous days closing price 
     OBV = previous day OBV - current days trading volume  
Divergence signals for example, if prices are going up and OBV is going down, that represents weakening of buying interest representing trend reversal.
Accumulation : persistent increase in OBV represents accumulation (buying pressure) which might be associated with upward price movement.
Distribution: persistent decrease in OBV represents distribution (selling pressure) which might be associated with downward price movement.
Volume preced price movement. Increse in volume often precedes change in price direction.
OBV indicates trend , reversal or breakout.   

Chaikin Money Flow (CMF) : It combines volume and price data to identify buying and selling pressure and reversal.
Money Flow Multiflier MFM = [(close-low) - (high-close)]/(high-low)
Money Flow Volume MFV = MFM * volume
Accumulation/Distribution line ADL = ADL Previous + MFV Current
CFM = ADL/Volume
CFM > 0 indicates buying pressure suggesting potential bullish trend 
CFM < 0 indicates selling pressure suggesting potential bearish trend 
Trend Confirmation : 
   Rising CMF during uptrend confirms the strength of upward price movement. Regression line of CMF with moving average can be used in strategy.
   Falling CMF during downtrend confirms the strength of downward price movement.
Divergance Signal : Divergence between price movement and CMF can signal potential reversal. If prices are rising but CMF is failing indicates weaking of buying and potential reversal trend.


  
