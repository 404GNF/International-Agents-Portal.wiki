## Word list: 
_Brochure_ - an informative document containing pictures and information about HZ University<br/>
_HZ Marketing worker_ - someone who has the rights to manage the information on the website<br/>
_International agent_ - someone who has the rights to distribute information about HZ University<br/> 
_User of the website_ - everyone who visits the website<br/>



# Initial requirements

### _Bogomil:_ 

#### 1. As an international agent*, I want to download a brochure* from the web page, so that I can show it to prospective students for HZ University.<br/>
GIVEN: The international agent is on the content page<br/>
WHEN: The international agent clicks the download button<br/>
THEN: The international agent downloads the content he wants to his computer<br/>
WHEN: There is an error in downloading<br/>
THEN: New window is shown that says what is wrong<br/>

#### 2. As an HZ Marketing worker*, I want to change information in the brochures*, so that I can edit the content on the web page. 
GIVEN: The HZ Marketing worker is on the content page<br/>
WHEN: The HZ Marketing worker clicks the edit button<br/>
THEN: The HZ Marketing worker can edit the content I want to modify<br/> 
WHEN: The changes are not saved<br/>
THEN: The old information is shown on the content page<br/>

#### 3. As an HZ Marketing worker*, I want to upload brochures* on the web page, so that I can show new information about the university. 
GIVEN: The HZ Marketing worker is on the content page<br/>
WHEN: The HZ Marketing worker clicks the upload button<br/>
THEN: The HZ Marketing worker uploads new content on the content page<br/> 
WHEN: There is an error in uploading<br/>
THEN: New window is shown that says what is wrong<br/> 


### _Axel:_ 

#### 4. As a user of the website*, I want to change the language from English to Dutch(or the other way around), so that to understand the information on the website 
GIVEN: I am on the website<br/>
WHEN: I click on the flag icon that shows the language that I want<br/>
THEN: The information is translated to this language (by specific translation software)<br/>
WHEN: The information is not translated<br/>
THEN: New window shows that says it is not possible to change to this language<br/> 

#### 5. As an HZ Marketing worker*, I want to log in as an administrator, so that I have special rights to upload brochures*. 
GIVEN: The HZ Marketing worker is on the log in page<br/>
WHEN: The HZ Marketing worker fills his/her email and password<br/>
THEN: The HZ Marketing worker is logged in as an administrator<br/>
WHEN: There is an error in the logging in<br/>
THEN: A message with the error is shown<br/>

### 6. As an international agent*, I want to log in as an international agent, so that I have special rights to download brochures*. 
GIVEN: The international agent is on the log in page<br/>
WHEN: The international agent fills his/her email and password<br/>
THEN: The international agent logged in as an international agent<br/>
WHEN: There is an error in the logging in<br/>
THEN: A message with the error is shown<br/>
 

### _Andrew:_ 

#### 7. As a user of the website*, I want the website to have the color scheme of other HZ websites, so that the website is part of the HZ ecosystem. 
GIVEN: The user of the website is on the website<br/>
WHEN: The user of the website clicks on an orange button<br/>
THEN: The user of the website is redirected or a file is downloaded<br/>
WHEN: There is incorrect use of the color scheme of the website<br/>
THEN: The user is confused and his/her actions leads to unexpected results<br/>

#### 8. As an HZ Marketing worker*, I want some instruction on how to deploy the website, so that I can deploy the project. 
GIVEN: The HZ Marketing worker has access to a web-server<br/>
WHEN: The HZ Marketing worker follows the instructions<br/>
THEN: The International Agent Portal is deployed and usable<br/>
WHEN: The HZ Marketing worker does not follow the instructions<br/>
THEN: The International Agent Portal does not work<br/>

#### 9. As a user of the website*, I want the website to be responsive, so that I can use it on all my devices. 
GIVEN: The user of the website loads a page<br/>
WHEN: The user of the website uses a computer<br/> 
THEN: The user of the website can read and access every element of the website<br/> 
WHEN: The user of the website uses a smartphone<br/> 
THEN: The user of the website can read and access every element of the website<br/> 
WHEN: The user of the website uses a tablet<br/> 
THEN: The user of the website can read and access every element of the website<br/> 


### _Melvin:_ 

#### 10. As a student in a foreign country, I want to be able to download brochures and other files from the website, so that I can get information on if I want to join HZ. 
GIVEN: The student is on the website<br/>
WHEN: The student downloads a brochure or other file<br/> 
THEN: The file is retrieved from the database and sent to the user<br/> 
WHEN: The file is not found<br/> 
THEN: There is an error message saying file not found<br/> 

#### 11. As an International Agent*, I want the social media, Blog and YouTube video* links to HZ accounts be linked in the website, so that the Agent can visit the page and inform prospective students about them. 
GIVEN: The International Agent is on the home page of the website<br/> 
WHEN: The International Agent search for a social media link<br/> 
THEN: The International Agent can be redirected fast and easily<br/> 
WHEN: There is an error in the redirection of the website to the HZ website<br/> 
THEN: An error message is shown<br/>

#### 12. As a user of the website*, I want to be able to predict where information is on the website, so that I can find it easily. 
GIVEN: The user is on the home page<br/> 
WHEN: The user wants to go to a page with specific information<br/> 
THEN: The user is able to predict where this information is based on the names of the links in the navbar<br/> 
WHEN: There is confusion in the naming of the categories in the navbar<br/> 
THEN: The user cannot find easily the information that he/she wants<br/>


### _Aadya:_

#### 13. As a user of the website*, I want to be able to search and filter among the amazing posters the website can offer, so that I can find more relevant posters to my case/liking. 
GIVEN: The person is looking at all the items<br/>
WHEN: The person has an idea in mind of what actually he/she is looking for<br/> 
THEN: The person can easily use the search and filter functions above the ‘gallery’ of items<br/> 
WHEN: There is not search and filter functions<br/> 
THEN: The user cannot find quickly the information that is relevant in his/her case<br/> 

#### 14. As a HZ Marketing employee, I want to keep the login and download history made by the International Agents, so that I can keep track of the downloaded content.  
GIVEN: The HZ Marketing employee is on the page about keeping track of users’ activity<br/> 
WHEN: The HZ Marketing employee choose a certain brochure<br/> 
THEN: Information about this brochure is shown<br/> 
WHEN: There is an error in the software assigned with keeping track of the activity of users<br/>  
THEN: The HZ Marketing employee is informed about the error by message<br/> 

#### 15. As an International Agent*, I want the portal to have a regularly updating news section about the promotion related events and webinars, so that we can login and be aware of them and can inform and encourage the prospective students to attend. 
GIVEN: The International Agent is on the welcome page of the website<br/> 
WHEN: The International Agent clicks on the news section<br/> 
THEN: The International Agent can see all news which is up to date<br/> 
WHEN: The International Agent can see only out of date news<br/> 
THEN: The International Agent sends report about no updating the news section<br/> 


### _Jonah:_ 

#### 16. As a user of the website*, I want to be able to contact the HZ Agencies Department, so I can ask questions about the site and its content. 
GIVEN: The user is on the contact page of the website<br/> 
WHEN: The user wants to ask questions to the department located at HZ<br/> 
THEN: The user can get the contact information from a distinct tab, which includes the contact information of the agency department<br/> 
WHEN: There is wrong information about the contacts<br/> 
THEN: The user is disappointed and may not visit the website again<br/>

#### 17. As an HZ marketing worker*, I want to be able to easily update the site's data, so the content of posters, contact information and study information keeps being relevant. 
GIVEN: The HZ Marketing worker is on the admin panel<br/>
WHEN: Certain information becomes outdated and has to be updated onsite<br/> 
THEN: The HZ Marketing worker has an input field to add files and text-boxes, which can later be saved<br/> 
WHEN: The files are too large and not compatible<br/> 
THEN: An error message shows up, explaining that the file is not supported or too big, dependent on the situation<br/> 

#### 18. As an International Agent, I want to be able to develop easy contact with the marketing agents through a chat box, so that I can conveniently state my queries and concerns. 
GIVEN: The International Agent is on the chat box<br/>
WHEN: The International Agent sends his/her message<br/> 
THEN: The message is sent successfully<br/>
WHEN: The message cannot be sent<br/> 
THEN: A message with information about the error is shown<br/>
