LWS - Line Weighted Score - is a simple yet effective approach to indexing the keywords in a job posting or CV. It has only few rules:

* words on the same line have equal score
* words down the lines have lower score
* when a word appears several times it gets the highest score of all the occurrences
* there can not be more than 3 words on one line 
* matching words multiply its scores

---

Imagine John is a web developer and is looking for a job with the preferences that javascript, angularjs jobs come first, then come javascript, nodejs and mongo, then come jobs for html, css and last comes a fall-back to a graphical designer role.

In his CV John puts his skills on separate lines like this:

javascript, angularjs  
javascript, nodejs, mongo  
html, css  
photoshop  

Words in the first line - javascript, angularjs - each get the score of 1, by the formula (Number of lines from the bottom / Total lines) : 4/4 = 1

Words on the second line - javascript, nodejs, mongo - each get the score of 0.75: 3/4 = 0.75 (this line is third from the bottom)

Words on the third line - html, css - each get the score of 0.5: 2/4 = 0.5 (this line is second from the bottom)

Word on the last line - photoshop - gets the score of 0.25: 1/4 = 0.25 (this line is first from the bottom)

---

But Sara is looking for a job as a web designer first and then maybe a developer. She writes about her skills like this:

photoshop  
powerpoint  
paint  
gimp  
html, css  
javascript  

Her scores will be:  
photoshop : 1  
powerpoint : 0.83  
paint : 0.67  
gimp : 0.5  
html, css : each 0.33  
javascript : 0.17  

---

Now Company AA is looking for a web developer with more focus on the frontend work involving valilla javascript, also requiring html and css and only sometimes involving photoshop or any other graphical editor. They structure their job posting like this:

javascript  
html, css  
photoshop, gimp  

And the scores will be:  

javascript : 1  
html, css : each 0.67  
photoshop, gimp : each 0.33  

---

When the matcher runs it finds John's and Sara's CVs and combines their scores with the scores in the job advert like this:

For John:  
javascript : 1 * 1 = 1 (both the CV and job advert have max 1 for javascript)  
angular, nodejs, mongo : 0  
html, css : (0.5 * 0.67) + (0.5 * 0.67) = 0.67 (two words match)  
photoshop : 0.25 * 0.33 = 0.08  

Total: 1.75  

---

For Sara:  
photoshop : 1 * 0.33 = 0.33  
powerpoint : 0  
paint : 0  
gimp : 0.5 * 0.33 = 0.17  
html, css : (0.33 * 0.67) + (0.33 * 0.67) = 0.44  
javascript : 0.17 * 1 = 0.17  

Total: 1.11  

---

The matcher will put John's CV higher in the feed than Sara's for this job advert.