## More on the digital methods

Mallet was the first topic modeling tool that I used for the current project. 

### Mallet 
What is Mallet? 

Mallet is an open source [toolkit](https://mimno.github.io/Mallet/) that can be used for distant reading and topic modeling. The topic modeling feature of Mallet is useful for analyzing untagged text. Mallet is not a software that can downloaded and ran on a device, instead downloadable package of files that require Java to operate. Terminal or command line is the the primary place of engaging with this tool. This felt unusual for me at first, however, I was able to feel more comfortably through using existing tutorials and practicing.        

To I used this [tutorial](https://learn.scds.ca/text-analysis-3/lessons/mallet.html) created by the Sherman Center for Digital Scholarship. 

### Why did I pivot to using Python and spaCy?

After a numerous tests with Mallet, I decided to pivot and use Python and spaCy for topic modeling. The lemmatization of the text was that step that pushed me to explore easier and less time consuming ways to realize my project. As a result, I pivoted to using Python and spaCy for topic modeling. These tools were arguably more complex to utilize as coding is required to use them. However availability of online tutorials and guidelines made the process of learning more accessible, for a beginner like myself. I should note that spaCy already contained a trained library for pre-processing texts in Russian language. 

Please note that topic modeling using spaCy does NOT work on the recent Python version. For my purpose, I downgraded to version 3.12. 

For the pre-preprocessing of the text, I undertook the below steps: 

- Extract the text from each brochure into a separate Google Docs file which I subsequently saved as a new txt file
- Lemmatize the text, which means to convert each word in the corpus to its infinitive form
- Identify an appropriate stop word list and add to the project folder. I forked a comprehensive list of stop words which can be found in the repo of the current project.
- Remove the stop words from the corpus
- Process the texts and review the visualizations
- Record and interpret the findings

I documented my process in details in this Google Sheet [file](https://docs.google.com/spreadsheets/d/1WJqD3pefQvqm_7P4_fsjvtYJ_cCSSoVbIeO1uvRs0uo/edit?gid=0#gid=0). 
 
### See my twine wireframe below. (coming soon)


### Gensim
### spaCy
### python3

