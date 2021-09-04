# Natural Language Processing 
## ICE Assignment 1
### Team Members - Soumya Bhandari, Amanullah Shareef, Syed Araib Karim
***


### Image url - [Frequency Graph](https://imgur.com/a/EXKAmMQ)
### Coding Exercise Questions
#### Question 1. Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.
Answer - According to English languages, stopwords plays a vital role in forming sentences and speaking. But they do not have meaning. Stop words are the commonly used words. In NLP, it is important to eliminate stopwords. If the sentence does not contain any stopwords, the amount of memory required for storing is reduced. The fundamental goal of employing natural language processing is to extract meaningful terms from text that will aid NLP models. We may simply get rid of them by keeping a list of terms you regard to be stop words. In NLP we use Natural Language Toolkit (NLTK) for removing stop words.

For example – “This is my Class Assignment”
In the above sentence there are three stopwords like ‘this’, ‘is’, ‘my’. We can see that there is only two important words. Through this we can efficiently use memory.

#### Question 2. Based on high frequency words what information you can extract from the graph?
Ans- According to the graph, the ten most common are listed there. It signifies that these ten keywords appear repeatedly on the xSpace webpage. As a result, they occur frequently. The highest frequency words are those that describe the topic of the website.

#### Question 3. Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?
Ans - Yes, additional graphs/plots for the frequency distribution are possible. There are numerous plots available, including bar graphs, pie charts, histograms, and scatter plots. The most appropriate graph for this type of data, in my opinion, will be a bar graph. Due to the fact that the bar graph is
-	It can be easily understood
-	Mainly used for frequency distribution
-	Summarize a big quantity of information in a graphic
####      Graph URL -[Bar Plot ](https://imgur.com/a/NOoMzuK)

#### code 
`import pandas as pd`

`import matplotlib.pyplot as plt`

`import seaborn as sns`

`all_fdist = nltk.FreqDist(clean_tokens).most_common(10)`

`all_fdist = pd.Series(dict(all_fdist))`

`fig, ax = plt.subplots(figsize=(7,7))`

`all_plot = sns.barplot(x=all_fdist.index, y=all_fdist.values, ax=ax )`

`sns.set_theme(style="darkgrid")`

`plt.xticks(rotation=10);`
`#### Output ![bar graph](https://imgur.com/a/NOoMzuK)`

