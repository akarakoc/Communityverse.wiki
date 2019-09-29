**Task**
-Setting up project repository and investigation of wikidata API

**Duration**
~3hours

**Type of work**
1. SWE573 repository has been created
2. Readme of the repository is modified.
3. An issue is created and assigned to me.
4. Wikidata API is investigated, several types of requests are submitted.
5. By using the following code as a baseline, the following api requests has been done for the following types of requests:
     -Search for a title or text
     -Fetch results in an OpenSearch format
     -Search for wiki pages near a location
     -Search for a language
     -Perform a prefix search for page titles

`#!/usr/bin/python3

import requests

def apireq(search, prm):
	S = requests.Session()
	URL = "https://en.wikipedia.org/w/api.php"
	R = S.get(url=URL, params=prm)
	return R
	
def main():
	SEARCHPAGE = ""		
	PARAMS = {
		"action": "query",
		"format": "json",
		"list": "search",
		"srsearch": SEARCHPAGE
	}
	R=apireq(SEARCHPAGE,PARAMS)	
	DATA = R.json()
	print (DATA);
	
if __name__== "__main__":
	main()`
