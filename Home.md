# ICE1
## Code
`import urllib.request`
`from bs4 import BeautifulSoup`
`import nltk`
`nltk.download('stopwords')`
`from nltk.corpus import stopwords`
`import matplotlib.pyplot as plt`

`#reading spaceex wikipedia page by using urllib`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`
`html =  response.read()`

`#Converting html to html5 using BeautifulSoup`
`soup = BeautifulSoup(html, "html5lib")`
`text = soup.get_text(strip = True)`
`tokens = [t for t in text.split()]`
`clean_tokens = tokens[:]`

`#Obtaining high frequency words using NLP Frequency distribution`
`frequency = nltk.FreqDist(tokens)`
`keys =[]`
`values = []`

`for key,val in frequency.items():`
    `# Obtaining values with word frequency greater than5`
    `if val>5:`
        `print(str(key) + ':' +str(val))`
        `keys.append(key)`
        `values.append(val)`
    `else:`
        `tokens.remove(key)`

`#Graph with stopwords`
`frequency.plot(20,cumulative= False)`

`#Ignoring stop words`
`for token in tokens:`
    `#Ignoring integers`
    `if str(token).isdigit():`
        `clean_tokens.remove(token)`
    `#Ignoring Stopwords`
    `if token in stopwords.words('english'):`
        `clean_tokens.remove(token)`

`#Calculating Frequency after removing stopwords`
`final = nltk.FreqDist(clean_tokens)`

`#Plotting first 10 high distribution words`
`final.plot(10,cumulative= False)`

`#Representing other form of frequency visualization`
`plt.bar(keys[0:10], values[0:10], color='green')`
`plt.show()`

### Graph without removing stopwords
![Before Removing stopwords](https://github.com/prathyushadaroor/NLP-Course-/blob/main/ice1-image/Without_Removing_StopWords.png)

### Graph after removing stopwords
![After removing stopwords](https://github.com/prathyushadaroor/NLP-Course-/blob/main/ice1-image/After_Removing_Stopwords.png)

## Question & Answers:
Team: Prathyusha Daroor,
								Likita Chamakura,
							      Sowrab Sahini,
								       Naga Srija Guntupalli
		
**1. Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.**

Stopwords are common words in a language such as prepositions, articles, conjunctions. They are useful in a language to establish relationship between things. Examples of stop words are ‘I’, ‘that’, ‘of’, ‘and’, etc. 
In Text Mining and Natural Language Processing, Stopwords are considered as words that are not much useful or does not gain much importance or convey little information in the context.

Stop words are eliminated in NLP Frequency Distribution to improve accuracy of the context, as there are only few meaningful tokens which are meaningful which will be left when stop words are removed.
For ex- Google search engine also removes stopwords to retrieve data from database efficiently and for fast retrieval.

**2. Based on high frequency words what information you can extract from the graph?**

Frequency of a word defines how common a word is and its occurrence count in the context.
The words which occur most often are called high frequency words.
In the graph obtained by tokenizing the text, we have filtered words whose occurrences are more than 5 times to know the meaningful tokens and to know what the graph is talking about on the higher note i.e., insights of the graph.


**3. Can you provide different visualization for frequency distribution? If yes, please perform. If no, why**

Yes, we can provide different forms of visualization for frequency distribution such as bar graphs, pie charts, histograms. 
Representing frequency distribution in the form of histograms is given as below:
 ![Histogram Representation](https://github.com/prathyushadaroor/NLP-Course-/blob/main/ice1-image/Other_Visulization.png)

