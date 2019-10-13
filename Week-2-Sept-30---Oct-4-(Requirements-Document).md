### Task
-Creating requirements document

### Duration 
~6 hours

### Type of work
***

****1.Introduction****

In this project course, a community page will be created in order to share structured data or emergency need lists by people. By using the community application, people can share structured dat types of their common interests. Also for emergency cases or charity organizations, people can create emergency need list and other people can contribute them in an organized way.

***

****2.Overall description****

The application will be based on web. People can see community pages and contents as an authenticated or unauthenticated user. However only authenticated and authorized user can change or insert data to the application. In order to do this, people should first log on the page. Then they can either create community or contribute existing community. 

There will be two types of contributions. In the first scenario, people can open a community and share their structured data at there. Community users can insert additional data and enrich them. Data types and labels will be determined by community lead who is the creator of the community. Community lead also can give permission to other users to do this activities. For the second scenario, in emergency cases or some kind of organized events, people can open a community and make an emergency need list. The contributors supply needing in an organized way.

***
****3.Requirements****

3.1. Non-Functional requirements

| Requirement ID: | NR1 |
| ------------- | ------------- |
| Requirement Title: | User Interface |
| Requirement: |GUI will be web based page and include the folllowing pages:<ul><li>Login page</li><li>User profile</li><li>Community page </li></ul> |


| Requirement ID: | NR2 |
| ------------- | ------------- |
| Requirement Title: | Hardware |
| Requirement: |  Application will be hosted on a web server which may be on-premise or cloud IaaS. |

| Requirement ID: | NR3 |
| ------------- | ------------- |
| Requirement Title: | Software |
| Requirement: |  Following software components will be used in order to run the application:<ul><li>Front-End: styling framework, javascript</li><li>Back-End: backend framework</li><li>Database</li><li>Web service</li></ul>|

| Requirement ID: | NR4 |
| ------------- | ------------- |
| Requirement Title: | Communication |
| Requirement: |  Users will communicate with the application over HTTP/HTTPS ports. Also application and database will connect via correspondig DB (localhost or remote) port. |

| Requirement ID: | NR5 |
| ------------- | ------------- |
| Requirement Title: | Performance|
| Requirement: | The server should handle multiple connections and multiple user interactions with minimum latency and performance issues. |


***


3.2. Functional requirements

| Requirement ID: | FR1 |
| ------------- | ------------- |
| Requirement Title: | Registration |
| Requirement: | Users should register via registration page in order to create or contribute communities. Registration should be via username, e-mail address and password. After submitting this information, approval e-mail should be sent to the user and after clicking on the link, user should registered to the system. |

| Requirement ID: | FR2 |
| ------------- | ------------- |
| Requirement Title: | User Profile |
| Requirement: | Users can edit their profiles, add connections and tag their interest topics. |


| Requirement ID: | FR3 |
| ------------- | ------------- |
| Requirement Title: | Community Page |
| Requirement: |<ul><li>Authenticated users can create a community with a name and description. Community builder and users can insert structured data types with  tags.</li></ul><ul><li>People can also create community for emergency need lists and organized events, users can add or contribute the needing.</li></ul>


| Requirement ID: | FR4 |
| ------------- | ------------- |
| Requirement Title: | Suggestions |
| Requirement: | In each community page, related wikidata suggestions should be emerged to the users input panel and users can choose appropriate ones.|


| Requirement ID: | FR5 |
| ------------- | ------------- |
| Requirement Title: | Search |
| Requirement: | Ordinary and authenticated users can search the communities with a keyword and can read or retrieve  desired ones.|


| Requirement ID: | FR6 |
| ------------- | ------------- |
| Requirement Title: |Private communities |
| Requirement: | Private communities should only be seen by the authorized people who are authorized by community leader. |


| Requirement ID: | FR7 |
| ------------- | ------------- |
| Requirement Title: | Wikidata Links |
| Requirement: | Users should be navigated the corresponding wikidata page when they click the suggested tags.|


| Requirement ID: | FR8 |
| ------------- | ------------- |
| Requirement Title: | Community Content |
| Requirement: | Community leader should create data types and names which users can enrich|

| Requirement ID: | FR9 |
| ------------- | ------------- |
| Requirement Title: | Data types |
| Requirement: | People can determine and insert text, file(audio,video,document), and other structured data to the system |

***


 