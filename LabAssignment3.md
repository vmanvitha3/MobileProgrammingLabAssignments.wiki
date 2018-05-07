### Mobile Programming Lab Assignment 3

### Source Code:

<a href= "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/tree/master/Lab3/Source/Lab3Assignment">Click here</a>

***


**Objective:**

To create an android application which helps for TOEFL exam preparation.

**Features:**

* This application integrates the following features together.

    •	Speech to text

    •	Text to speech

    •	SQLite
* It also contains questions related to few general topics using which user can store his responses for future reference using SQLite.


**Steps:**

* In the MainActivity.java we have ListView displaying the list of topics to practice for TOEFL speaking section.

**Input/Output Screenshots:**
 

<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/code1.PNG">



<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img1.jpeg">



* When the user clicks on one of the topics it opens another activity where a question is displayed in TextView and it is read out loud using Text to speech feature using in QuestionActivity.java. This is performed when the user clicks on Listen button
List of topics stored in strings.xml to display in ListView:


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/items.PNG">


**Input/Output Screenshots:**


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/code2.PNG">



<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img2.jpeg">



<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img3.jpeg">



<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img4.jpeg">
 

* User can record response using Speech to text feature using speaImageView and save response using into SQLite database for future reference. 

**Input/Output Screenshots:**


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/code3_1.PNG">


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/code3_2.PNG">


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/code3_3.PNG>



<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img6.jpeg">


<img src = "https://github.com/vmanvitha3/MobileProgrammingLabAssignments/blob/master/Lab3/Documentation/img5.jpeg">

 
**Configurations:**

* Android Studio with JDK needs to be installed in pc
* Used SQLite Database to store speech to text output text generated.

**Limitations:**

* Text to speech is used only to hear questions but not the responses.
* When a user clicks on the topic he can hear question-related to that topic using text to speech feature. User responses are limited to storage. Text to speech can be implemented for user responses as future work.