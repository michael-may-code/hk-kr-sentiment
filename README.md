Stock Market Sentiment Analysis and Price Prediction
1. Project Overview

This project analyses stock market sentiment and explores its relationship with stock price movements in Hong Kong and South Korea.

The project combines:

Stock price data using Yahoo Finance.
Financial news collected using Exa.
Social media posts collected using Apify.
Multilingual sentiment analysis using XLM-RoBERTa.
Machine learning predictions using Ridge Regression.
2. Stocks Covered
Hong Kong
Tencent (0700.HK)
Alibaba (9988.HK)
Meituan (3690.HK)
Xiaomi (1810.HK)
HSBC (0005.HK)
South Korea
Samsung Electronics (005930.KS)
SK Hynix (000660.KS)
NAVER (035420.KS)
Kakao (035720.KS)
Hyundai Motor (005380.KS)
3. Data Sources
Yahoo Finance: Historical stock prices.
Exa: Financial news.
Naver: Korean stock discussions.
Telegram: Hong Kong and Korean stock-related messages.

LIHKG was tested, but its scraper returned no data. Therefore, Hong Kong social sentiment coverage was limited.

Naver data collection was conducted in limited quantities. Automated collection should respect the platform's rules.

4. Sentiment Analysis

The CardiffNLP multilingual XLM-RoBERTa sentiment model was used to classify collected text.

Sentiment scores were calculated as:

Sentiment = Positive Probability - Negative Probability

Positive scores indicate positive sentiment, while negative scores indicate negative sentiment.

5. Machine Learning

Ridge Regression was used to estimate the next hourly stock price return.

Features included:

Previous stock return.
Number of social media mentions.
Average social media sentiment.
Average news sentiment.

The data was split chronologically into training and testing sets.

6. Results

The model generated experimental predictions for the selected stocks.

The prediction results are saved in predictions.csv.

Visualisations include:

Current versus predicted stock prices.
Predicted percentage price changes.
Social media sentiment by stock.
7. Limitations
Social media coverage was uneven across stocks.
Hong Kong social media data was particularly limited.
Some stocks had news data but no social media mentions.
LIHKG scraping returned no data.
Sentiment classification may misinterpret financial language, slang and sarcasm.
Limited historical data may reduce model reliability.
Predictions are experimental and should not be treated as investment advice.
8. Conclusion

This project demonstrates how financial news, social media sentiment and historical stock prices can be combined to explore stock market trends.

The results show the potential of multilingual sentiment analysis for financial research, while also highlighting the importance of sufficient and balanced data collection.
