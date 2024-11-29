# 1. Introduction
Turkish Financial Sentiment Analysis (SA) is crucial for understanding the impact of investor and
public sentiment on stock prices and market dynamics. On digital platforms like social media,
investors' emotions can directly influence market behavior. In the Turkish financial sector, sentiment
analysis aids in predicting investor behavior, managing risk, and supporting strategic decision-making
processes.
The goal of this project is to analyze Twitter/X data related to Turkish companies to identify positive,
negative, or neutral sentiments. This analysis helps in gaining insights into market trends and
measuring public perception of companies, providing a strategic information source for financial
decision-makers and investors.

# 2. Sentiment Analysis
Sentiment analysis is an approach used to understand the mood and attitude expressed in texts.
Twitter can be thought of as a microblogging platform with a diverse demographic structure,
consisting of users from various cultures with countless different dialects and jargon. When texts
are written informally or contain social media jargon, sentiment analysis requires a more careful
and detailed approach [1], often necessitating the inclusion of emojis and abbreviations in the
algorithms. The texts under consideration are classified as positive, neutral, or negative. In this
section, we will discuss sentiment analysis, Turkish sentiment analysis, and sentiment analysis in
financial data.
## 2.1 Sentiment Analysis Levels
Sentiment analysis can be approached at four levels: Document Level, Sentence Level, Phrase
Level, and Aspect Level [2]. For our project, the Aspect Level approach is more suitable, as it
is preferred for more specific subjects such as products, stocks, and sectors. Therefore, it is
deemed appropriate for tracking the sentiment associated with BIST100 companies. These
levels are summarized below.
### a. Document Level
At this level, sentiment analysis is performed on the entire document, assigning a
single polarity (positive, negative, or neutral) to the entire text. It is commonly used
to classify large blocks of text, like book chapters or pages. Both supervised and
unsupervised learning methods can be applied at this level. However, this approach is
often domain-dependent and may be inadequate for more focused analyses.
### b. Sentence Level
In sentence-level analysis, each sentence is evaluated individually, and a sentiment
polarity is assigned to each. This is especially useful when a document has a mix of
sentiments. Sentence-level analysis requires more training data and processing
resources than document-level analysis. It is also crucial for handling more complex
tasks, such as conditional sentences or ambiguous statements.
### c. Phrase Level
Phrase-level analysis identifies and classifies the sentiment of phrases within the text.
This approach is beneficial for texts like multi-line product reviews, where each
phrase may convey a distinct sentiment. Phrases are generally shorter and may carry
clearer sentiments than full sentences, and this level can also provide insights into
demographic and socio-psychological characteristics.
### d. Aspect Level
In aspect-level analysis, sentiment is assigned to each aspect within a sentence (such
as specific products or stocks). Multiple aspects may exist within a single sentence,
and each aspect is analyzed individually for sentiment. This allows for a detailed
understanding of sentiment towards each aspect, resulting in an aggregated sentiment
for the entire sentence.

## 2.2 Sentiment Analysis Process
### a. Data Extraction
The first step in Sentiment Analysis is collecting or creating text data for analysis.
This data can come from third-party sources, web scraping, or various data types.
### b. Data Pre-processing
Unstructured data is cleaned and reduced in size to prepare it for analysis. Steps
include:

● **Tokenization:** Breaking text into smaller units.

● **Stop Words Removal:** Removing irrelevant words.

● **PoS Tagging and Lemmatization:** Identifying structural elements and root
forms of words.

### c. Feature Extraction

**i. Bag of Words (BoW)**
The BoW model converts text into a numerical vector by creating a
vocabulary of unique words and encoding sentences based on word frequency
or count. However, it ignores word order, sentence structure, and syntax,
which can reduce contextual understanding. TF–IDF is a common extension
of BoW that considers the importance of words in context.

**ii. Distributed Representation**
Distributed representation (or word embedding) represents words in vector
space where each vector position contributes information. Common methods
include:

**● Word2Vec:** A neural network model with CBOW (predicts current
word from context) and Skip-Gram (predicts context from current
word).

**● GloVe:** Generates word embeddings by capturing global word
co-occurrence information from a corpus, with fast parallelized
training.

Other methods include Doc2Vec and FastText, which capture more
contextual information.

### d. Feature Selection
Feature selection removes irrelevant or redundant features to improve classification
accuracy. Main methods include:

● **Filter Approach:** Selects features based on data properties, without using
machine learning. Common measures include Information Gain,
Chi-square, and Mutual Information.

● **Wrapper Approach:** Evaluates feature subsets based on machine learning
performance, but is computationally intensive. Uses methods like Naïve
Bayes and SVM with feature subset generation strategies.

● **Embedded Approach:** Integrates feature selection into the model training
process, often using decision tree algorithms (e.g., CART, C4.5) and
LASSO.

● **Hybrid Approach:** Combines filter and wrapper methods to balance
performance and efficiency, often yielding high accuracy for sentiment
analysis.[3]

## 2.3 Sentiment Analysis Methods
### a. Machine learning‑based approaches
Traditional methods like Naive Bayes and Logistic Regression are widely preferred in
sentiment analysis projects due to their speed and relatively low computational
requirements [4]. Naive Bayes is known for its efficiency, especially with large datasets. This method
classifies text based on probabilities, assuming that each word is independent of the
others. Despite its simplicity, it can yield effective results in text classification and
sentiment analysis. However, its assumption of word independence can sometimes
limit its sensitivity, as it overlooks dependencies within the text.

![image](https://github.com/user-attachments/assets/d6f21f70-537e-4598-b6fd-07ac3d9dc03c)


Logistic Regression attempts to classify data using a linear model and calculates the
probabilities for class labels. This model can perform well with text data, particularly
on datasets with a limited number of features. According to the article, both methods
are especially favored for quick prototyping and basic sentiment analysis tasks,
though they may fall short compared to deep learning-based methods like LSTM and
CNN.

![image](https://github.com/user-attachments/assets/53dcaa32-37fa-4961-9bd5-38876193424c)

Support Vector Machines (SVMs), developed by Vapnik, have gained increasing
acceptance due to their appealing features and strong performance. This method is
based on the principle of structural risk minimization, rather than the empirical risk
minimization used in traditional machine learning methods, resulting in superior
performance. Initially designed to solve classification problems, SVMs have since
been adapted to the domain of regression problems as well.

![image](https://github.com/user-attachments/assets/39d68ab2-66e0-4f15-ba62-09d6b9a59627)

### b. Deep learning‑based approaches
Deep learning, a subset of machine learning, utilizes deep neural networks and has
been widely adopted in sentiment analysis due to its capacity to model complex
patterns in text data. Numerous studies review and compare deep learning methods
for sentiment analysis. For example, Dang et al. (2020) analyzed 32 papers and
assessed the performance of models such as Deep Neural Networks (DNN),
Convolutional Neural Networks (CNN), and Recurrent Neural Networks (RNN) on
multiple datasets. They found that RNN models, particularly with word embeddings,
achieved the best results, though at a much higher computational cost compared to
CNNs.
Common deep learning models applied in sentiment analysis include CNNs, Long
Short-Term Memory (LSTM) networks, and Gated Recurrent Units (GRU). LSTM
networks are especially effective for capturing long-term dependencies, making them
suitable for sentiment analysis tasks, as noted by Yadav and Vishwakarma (2019),
who also highlighted the promise of attention-based networks and Capsule Networks
in improving sentiment classification accuracy.

![image](https://github.com/user-attachments/assets/529df3a8-d647-4b54-ba08-22d310efcda9)

### c. Lexicon-Based Approaches
Lexicon-based approaches identify sentiment by scanning for positive or negative
words listed in lexicons. This method doesn’t require training data but is
domain-sensitive, as different domains (e.g., movie reviews vs. Twitter) need tailored
lexicons. Lexicons are built via dictionary-based or corpus-based approaches, where
the former uses synonym/antonym expansion and the latter identifies sentiment words
through co-occurrence in domain-specific corpora.
### d. Hybrid Approaches
Hybrid approaches combine machine learning and lexicon-based techniques to
leverage the strengths of both methods. Recent research integrates symbolic and
subsymbolic AI, applying deep learning to detect patterns and symbolic AI to build
commonsense knowledge bases like SenticNet. These approaches aim to enhance
natural language understanding by combining pattern recognition with structured
knowledge. Hybrid models like LSTM-CNN ensembles also show improved
sentiment analysis performance by integrating both model types’ strengths.[5]

## 2.4 Financial Sentiment Analysis
### What is Financial Sentiment Analysis?
Financial Sentiment Analysis is a technique used to understand investor sentiment in financial
data, particularly in stock predictions. By analyzing data from platforms like Twitter, this
approach examines the relationship between stock prices and investor moods. Studies show
that positive sentiment in tweets can correlate with upward trends in certain stocks, making
sentiment analysis a valuable tool in financial forecasting [6].
### Key Studies and Methods
Research in this field explores how social media sentiment affects stock prices, using
techniques from natural language processing (NLP) and machine learning. A study published
by PLOS ONE analyzed the effects of Twitter sentiment on stocks within the Dow Jones
Industrial Average. This research utilized event-based analysis to identify significant
short-term correlations between sentiment and stock returns during specific events. Such
event-based studies indicate that sentiment-driven data, especially during key events, can
provide valuable insights into stock valuation [7].

In another notable study, the Federal Reserve developed the Twitter Financial Sentiment
Index (TFSI) to observe correlations between financial sentiment and economic variables
such as equity returns, bond spreads, and monetary policy. The TFSI leverages FinBERT, a
specialized NLP model designed to analyze sentiment in financial text. Models like FinBERT,
RNNs, and LSTMs are effective in capturing long-term dependencies in text, making them
suitable for understanding market reactions based on sentiment.

These studies highlight the role of advanced NLP and deep learning methods in financial
sentiment analysis, demonstrating how models like LSTM, RNN, and BERT can help predict
sentiment-based stock movements by analyzing social media data.

# 3. Natural Language Processing (NLP) in Turkish Texts and Special Challenges
Studies in Turkish natural language processing (NLP), especially in certain areas such as financial
texts, are quite interesting and complex. The agglutinative structure of Turkish, ambiguities and
implicit emotional expressions are some of the main difficulties encountered in natural language
processing processes.
### ● Agglutinative Structure of Turkish
Derivation of roots with various suffixes in Turkish offers many possibilities that change the
meaning and function of the word. This makes morphological parsing difficult, especially for
language models. Any word can have hundreds of derivations, which makes word vectors and
language comprehension models more complex. Morphological parsing and root finding
methods for NLP models should therefore be considered more comprehensively.

### ● Ambiguities of Meaning
In Turkish, the same word can have different meanings with different suffixes or even with
the same suffix. In financial texts, terms like “interest” or “stock market” can have different
meanings depending on the context. This can be challenging for NLP models trying to
understand the correct context. Semantic parsing techniques in particular need to be effective
in resolving these ambiguities.

### ● Implicit Emotional Expressions
Emotional expressions in Turkish texts are usually indirect and can be interpreted differently
depending on the context. Identifying positive or negative emotional expressions in financial
texts is important for decision support systems. Therefore, emotional analysis in Turkish NLP
usually requires higher-level features and requires models that require fine-tuning.

## 3.1 Examples of NLP Studies in Turkish Financial Texts in Literature
### a. Morphological Segmentation Techniques
Due to the rich morphological structure of Turkish, most NLP methods used in
financial texts are based on morphological analysis. Tools such as Zemberek or
TRmorph are used to separate the roots and suffixes of Turkish words. Especially in
the analysis of financial reports, correct parsing is of great importance.[8][9]

**● ZEMBEREK**

What is Zemberek-NLP?
Zemberek-NLP is an open-source Turkish natural language processing
library. It was specifically developed to understand the complex language
structure of Turkish and to make sense of texts. The library can perform
morphological analysis of Turkish texts, grammar checking, sentence parsing
and many more operations. Zemberek is an indispensable resource for
Turkish natural language processing projects.
Features of Zemberek:

✔ Can parse sentences in Turkish texts and identify the structural
elements of the sentence.

✔ Perform morphological analysis of Turkish texts. Morphological
analysis provides detailed information about the roots, stems, suffixes
and grammatical information of a word.

✔ It is effective for correcting spelling errors in Turkish texts.

✔ It breaks the text into understandable parts and separates the words in
the text.

✔ It provides enhanced tools for language analysis and machine
learning-based tasks.

✔ Easy to integrate and use in language processing projects

**● TRmorph**

What is TRmorph?
TRmorph is a relatively complete finite-state morphological analyzer for
Turkish. The current version of the analyzer is licensed under the terms
of GNU LGPL.

### b. Sentiment Analysis
Studies on Turkish financial news and social media posts often include sentiment
analysis algorithms. Language models such as Turkish BERT or XLM-R, trained
according to the specific language structure of Turkish, are used to predict sentiment
trends in financial news.[10][11]

**● BERT**

What is BERT?
The BERT Algorithm, like many other algorithm updates by Google, was
developed to better understand queries and provide more accurate results to
its users. The BERT algorithm can be explained as a natural language
processing technique that uses artificial intelligence and machine learning
technologies together.
For example, before the BERT algorithm update, when a Brazilian traveler
made this query on Google about a US visa, they would encounter the
Washington Post’s news. Because Google could not correctly understand the
user’s intention here and presented the user with such a result. However, after
the BERT algorithm understood the query more accurately, especially with
the “to” conjunction in the query, and started to directly present the embassy
and consulate pages to the users.

**● XLM-R**

What is XLM-R?
It is a natural language processing model developed by Facebook AI and
designed to improve the performance of language modeling across languages.
As a multilingual version of the RoBERTa model, it has been pre-trained on
100 different languages, including Turkish. XLM-R shows strong
performance on texts in different languages, especially by bridging the gap
between language structures and meanings. The model is suitable for working
on morphologically rich and structurally diverse languages such as Turkish.
In context-sensitive texts such as Turkish financial news, XLM-R can analyze
sentiment trends more accurately thanks to its contextual interpretation
power. This model is widely used in tasks such as sentiment analysis, text
classification, and translation.

### c. Word Embeddings
Word representation models such as Word2Vec and GloVe are used to better capture the
meaning in Turkish financial texts. In particular, domain-specific embeddings are useful in
capturing the complex semantic relationships in Turkish financial language.[12][13]

**● Word2Vec**

What is Word2Vec?
Word2Vec is an unsupervised and prediction-based model that tries to express
words in vector space and there are two main methods used to convert words into
vectors.
CBOW: This method uses surrounding words to guess a particular word, thus
learning its meaning by considering the context around the words.
Skip-Gram: This method tries to predict surrounding words using a selected
word. It can be more effective than CBOW, especially on low datasets.

**● GloVe**

What is GloVe?
It is a model developed by Stanford University that considers the global context of
words. Instead of relying on neighboring words in context like Word2Vec, GloVe
creates a vector based on the common occurrences of words in the entire text. In this
way, it determines the meanings of words by obtaining more information from their
overall distribution.

# 4. Named Entity Recognition (NER)
Named Entity Recognition is used to extract information, question answering and sentiment analysis
by getting strings which includes sentence, paragraph, or document, recognizing and classifying the
key entities that belong to each category. Names of people, organizations, locations, stocks and dates
are some examples.

## 4.1. NER in Financial Texts
The need for clear identification and classification of entities like market terms, companies,
financial reports, and news makes Named Entity Recognition more crucial in finance.
Because NER allows efficient data extraction by identifying and categorizing key entities, this
supports a wide range of financial tasks like sentiment analysis, news and report classification
and risk prediction.

## 4.2. NER in Turkish Texts
Using NER for Turkish language is quite challenging compared to English. This is because
for few reasons. [14][15]

### a. Agglutination
In Turkish, words are formed by adding multiple suffixes to the root word. Also, a
word can have more than one suffixes, and this makes morphological variations that
affects the complexity of NER system. Sometimes this can create long and hard to
understand word forms for traditional tokenizers.

### b. Word Order
Turkish is flexible about word order. It means position of key entities can change
sentence to sentence.

### c. Lack of Resources
Turkish has fewer pre-existing resources for Named Entity Recognition like
pre-trained models and articles. The lack of resources makes harder to train a NER
model for Turkish language.



















