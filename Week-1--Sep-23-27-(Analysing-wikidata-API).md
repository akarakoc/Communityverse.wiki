### Task
-Setting up project repository and investigation of wikidata API

### Duration
~3hours

### Type of work
1. SWE573 repository has been created
2. Readme of the repository is modified.
3. An issue is created and assigned to me.
4. Wikidata API is investigated, several types of requests are submitted.
5. GIT system has been analysed and which will be used for versioning of this project.
6. By using the following code as a baseline, the following api requests has been done for the following types of requests:

   * Search for a title or text
   * Fetch results in an OpenSearch format
   * Search for wiki pages near a location
   * Search for a language
   * Perform a prefix search for page titles

<pre><code>#!/usr/bin/python3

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
	main()
</code></pre>


***
### Wikidata Query Service

### Searching cats:
<pre><code>
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
</code></pre>

### Query result:


| Item | Item Label |
| ------------- | ------------- |
| [wd:Q378619](https://www.wikidata.org/wiki/Q378619) | cat|
| [wd:Q677525](https://www.wikidata.org/wiki/Q677525)| Orangey|
| : | : |


### Searching number of wikidata users:
<pre><code>
SELECT (COUNT(?item) AS ?count)
WHERE {
	?item wdt:P31 wd:Q5 .
}
</pre></code>

### Query result:
<pre><code>
5455064
</pre></code>
