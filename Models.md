Three models are used for price forecasting:

# Transformers
A transformer model for which user is able to modify the attributes as needed. The architecture is based on the paper “Attention Is All You Need”. Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Lukasz Kaiser, and Illia Polosukhin. 2017. Attention is all you need. In Advances in Neural Information Processing Systems, pages 6000-6010. For more info you can see the PyTorch [documentation](https://pytorch.org/docs/stable/generated/torch.nn.Transformer.html).

In the project its usage can be found in:  
https://github.com/r-vvch/DMLS_2022_stocks/blob/main/SimpleTransformer.ipynb

# Prophet
Prophet is a forecasting procedure from Facebook implemented in R and Python. It is fast and provides completely automated forecasts that can be tuned by hand by data scientists and analysts. For more info you can see its [documentation](https://facebook.github.io/prophet/).

In the project its usage can be found in:  
https://github.com/r-vvch/DMLS_2022_stocks/blob/main/Prophet.ipynb

# ARIMA
ARIMA model is a class of statistical models for analyzing and forecasting time series data. It explicitly caters to a suite of standard structures in time series data, and as such provides a simple yet powerful method for making skillful time series forecasts. For more info you can see statsmodels documentation [https://www.statsmodels.org/dev/generated/statsmodels.tsa.arima.model.ARIMA.html].

In the project its usage can be found in:  
https://github.com/r-vvch/DMLS_2022_stocks/blob/main/ARIMA.ipynb