**Series to Supervised:**
This was done by creating two different sequences: Input (t-n, .. , t-1) and Forecast (t, t+1, .., t+n)

**Differenced Series:**
Created a differenced by introducing diff = data[i] - data[i-interval]

**Model:**
An LSTM model as explained in detail on the next page. 

**Inverse transform:**
The recursive function inverse transform includes steps to invert scaling and invert differencing