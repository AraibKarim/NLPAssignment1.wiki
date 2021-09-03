Welcome to the NLPAssignment1


## Question 1
We use the stopwords function to remove the set of commonly used words in any language. Stopwords are not necessary in NLP frequency distribution because they are available in abundance in any human language.We remove stopwords to give more focus to the important information.

## Question 2
The frequency distribution is used to record the frequency of each word type in a document. The graph shows that words such as spaceX, planets and others are used more frequently. It can be used to give the topic representation of the website. For example here it shows we are talking about SpaceX, Space travel and more.

## Question 3
Yes, we can use a bar chart to show the frequency of the words.
`import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
all_fdist = nltk.FreqDist(clean_tokens).most_common(10)

## Conversion to Pandas series via Python Dictionary for easier plotting
all_fdist = pd.Series(dict(all_fdist))

## Setting figure, ax into variables
fig, ax = plt.subplots(figsize=(10,10))

## Seaborn plotting using Pandas attributes + xtick rotation for ease of viewing
all_plot = sns.barplot(x=all_fdist.index, y=all_fdist.values, ax=ax)
plt.xticks(rotation=30);`

![Bar Chart Representation of NLTK Frequency Distribution.](https://i.imgur.com/ejEbJU6.png)
