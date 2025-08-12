i#1)	Email Address Detection

import re
pattern = r'[a-zA-Z0-9_,+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+'
text = "Contact us at support@example.com or info@domain.org"
emails = re.findall(pattern,text)
print(emails)


#2)	URL Detection

import re
pattern = r'https?://(?:www\.)?[^\s/$.?#].[^\s]*'
text = "Visit https://www.example.com or https://blog.example.org for info"
urls = re.findall(pattern,text)
print(urls)


#3)	Date Detection: dd-mm-yy, dd/mm/yyyy Format
import re
text = "Today's date is 04/08/2025 or 04-08-25"
date_pattern = r'\d{2}[-/]\d{2}[-/]\d{2,4}'
dates = re.findall(date_pattern, text)
simple_dates = [f"{d[:2]}/{d[3:5]}/{d[-2:]}" for d in dates]
print(simple_dates)



#4)	Tokenize Sentence into Words				
       
import re 
sentence = "Hello,World! Let's tokenize this sentence."
words = re.findall(r'\b\w+\b',sentence)
print("words:",words)


#5)	Tokenize Paragraph into Sentences
import re
paragraph = "Hello world! This is a test. Let's see how it works? Great."
sentences = re.findall(r'[^.!?]+[.!?]',paragraph)
print("sentences:",[s.strip() for s in sentences])          


Output : 
<img width="651" height="141" alt="1000157410" src="https://github.com/user-attachments/assets/0eff5277-cdca-4b88-a682-9aeaeedb63b1" />
