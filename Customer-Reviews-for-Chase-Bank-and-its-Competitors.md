Customer reviews of Chase Bank were analyzed using natural language processing (NLP) techniques—such as sentiment analysis, topic modeling, semantic network analysis, and word cloud generation—implemented with Python libraries like NLTK,gensim, and wordclouds. Visualizations were created using Matplotlib, Tableau, and Gephi software to highlight key findings. These insights were benchmarked against reviews of competitors, including Bank of America, Citibank, and Wells Fargo, to identify satisfaction trends, recurring complaints, and emerging customer needs. The goal was to uncover strategic levers for enhancing the customer experience and strengthening Chase’s competitive position in the financial services landscape.

### Tools Used
* Python, Tableau, Gephi
* pandas, matplotlib, nltk, genism, wordcloud, requests, numpy
### Skills Learned
* Web scraping using the requests library
* Text cleaning
* Descriptive text analytics
* Sentiment analytics 
* Wordcloud generation
* Topic modeling based on the Latent Dirichlet Allocation (LDA) algorithm
* Semantic Analytics
### Steps
* Customer reviews for Chase Bank, Citibank, Bank of America, and Wells Fargo were scraped from the www.consumeraffairs.com website using Python Requests library.
* Text data underwent preprocessing and descriptive analysis to extract mean ratings, temporal rating trends, and related patterns.
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/locations.png)
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/rating_profile.png)
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/yearly-ratings.png)
* After removing non-alphabetic characters, a rule-based sentiment analyzer, VADER (Valence Aware Dictionary and sEntiment Reasoner), was used to classify reviews as positive, negative, or neutral.
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/sentiments.png)
* Preprocessed the data by tokenizing, generating bigrams, removing stopwords and corpus-specific terms, lemmatizing, and discarding short tokens to enable downstream analysis.
* Word clouds and the top 20 most frequent terms from positive and negative reviews were generated and compared across banks.
* Customer reviews from four banks were analyzed using probabilistic topic modeling with Gensim’s LDA implementation to extract latent topics reflecting customer expectations and priorities.
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/topics_profile.png)
* To uncover actionable insights, topic modeling was applied separately to positive and negative reviews of Chase Bank, allowing for a comparative analysis of customer sentiment themes.
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/topic_profile_chase.png)
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/topics.png)
* Using Gephi, semantic networks of the 1,000 most common bigrams from Chase reviews were generated. Network analysis was performed to evaluate degree, betweenness centrality, closeness centrality, and modularity, enabling the identification of influential terms and thematic communities.
### More Information
[Code](https://github.com/krishthw/Data-Science-Projects/blob/main/Bank-Customer-Reviews/Chase%20Customer%20Reviews.ipynb)


