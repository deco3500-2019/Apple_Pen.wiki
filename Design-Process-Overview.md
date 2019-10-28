
# Design Concept

Based on the domain we choose and research we did, we generated our design concept: Quiz Room. Teachers will post questions on the web-based user interface that is part of the application. The students will receive and answer the quiz questions through an app on their mobile devices, which makes up the second part of the application. A scoring system will keep track of the student’s scores during the lecture and calculate the top three majors’ scores and show it on a scoreboard when the teacher terminates the quiz session. Questions can be made and posted at any time throughout the lecture. Each question is accompanied by a time limit, which enhances the game-feel of the application. It can also be used to facilitate teachers’ need to track the progress of the class, mark attendance, quiz performance, individually and as a class. 

# Target Audience
Quiz Room faces lecturing students and lecturers. It can be used in the University and high school or any large-scaled class.

# Research
## Literature Review

Further investigation of the problem domain through reading current academic literature, we found the following factors that affect active participation in a large class. 
1. Even though PowerPoint is not the most revolutionizing in terms of technology —- When done right, the addition of colors, pictures, and sound makes it a productive pedological approach. 
2. People remember about 75% of what they see, hear and do simultaneously —- full engagement is key. 
3. The student that lack pedagogical technologies are creatively inferior that the ones who do not. 
4. Effectiveness of used technology is greatly determined bu the willingness and engagement of the teacher as well as the implementation. 
5. Presenting course material in unique and dynamic ways engages the students. 
6. Highlights that digital devices are extremely prominent students' daily lives, but this, in turn, has also provided new opportunities for students to be distracted in the classroom by social media, games, and the internet. 

And also, there are existing solutions which included in the literature that can potentially solve this problem.
1. Interactive polling with TurningPoint questions.
2. Making the only lecture outlines available as digital notes. 
3. Twitter in the classroom. 
4. Evaluation of computer tools for idea generation and team formation in project-based learning. 
5. BreakoutEDU is an educational game platform that is full fo all kinds of highly compelling and visually stimulating media. 

Please click the link below for more details about the process of literature review.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/2

## Interview

We conducted an interview which aims to investigate the real feedback and advice from our target user group. 

To construct interviews we must look at general design considerations (across key interaction design, CSCW, emotional design issues) which is compounded by manifestation and genre-specific issues to understand what considerations we must identify and understand with our research methods. Below are some relevant considerations that might help construct specific research methods, e.g. interviews.
1. People/groups/multi-user
2. CSCW Considerations
3. Context 
4. Privacy/Security
5. Technology
7. Social
8. Mobile
9. Mobile Social
10. Persuasive computing

### Result

In the process of interview, we found that it is a common phenomenon for college students to not participate pr inactive participate in the lecture because theoretical work is much more than practical work which further leads to interest losing and distraction. Also, we asked about the opinion and feedback on existing in-class technology such as Kahoot. This feedback can help us to absorb the advantages and avoid the disadvantages of our design. 

Pleaser click the link below for more details about the process of the interview.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/1

# Card Sorting & Generate Ideas & Establish Requirements

To find some insights from the feedback we received from the interviewee. we analyze our raw data and write each of them on a card. And then do card sorting on workshop to find the relationship between data . In this step, we start generating specific ideas for our application we want to test. Including ideas on the technologies we want to use, user interfaces, potential interaction flows and key functions that our application might have. 

### Process 

![WechatIMG239](https://user-images.githubusercontent.com/54489989/66455968-9b77b200-eaaf-11e9-8958-1f767293ef69.jpeg)
![Requirements](https://user-images.githubusercontent.com/25436721/65656400-1928d000-e063-11e9-8401-9cca6391d24f.jpg)

Please click the link below for more details of this process.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/3

https://github.com/deco3500-2019/Apple_Pen/issues/4

### Result

The most important core component of our system:
The ability to connect between a lecturer device and student device - Everyone connects to the lecturer -> Lecturer device is a locally hosted server that every student device connects to (clients). (Maybe node can be used for this?) Storing data can be done with simple JSON files since its just for prototyping purposes.

The first theme identified from users: Game element, competition

1. Idea: Have a scoreboard at the end of each lecture
2. Idea: The ability to create ranking groups, e.g rankings within a major, program, etc -> introduces an additional element of competition, i.e between groups and within users of that group.
3. Public ranking boards only show "fake" names that a user can choose -> users can be anonymous and the game is still "chill"
4. Quick answers are rewarded
5. After each question display your position on the scoreboard, and the number of people that have answered this question (real-time update while answering -> people will feel stressed to answer more quickly)
6. Each question have a time limit

Second identified: Anonymity
1. Public ranking boards only show "fake" names that a user can choose -> users can be anonymous and the game is still "chill"

Second identified: Response
1. Users will know if they answered correctly or not after the time limit on each question is over -> Because appreciated immediate response and can compare progress on curriculum

User habits with technologies:
1. Teachers require easy setup and accessibility and students always bring laptops and phones -> We are going to use a web app. Users like this aspect of kahoot.
# Design Tool
Based on the feedback of the interview and the card sorting result, we have gained some essential insights from our research. We have already confirmed our design concept for the Quiz Room and set our target users as high school students, college students, and lecturers. Then, we created three different personas for different user groups and set two possible scenarios for our design (including one fringe scenario). We also drew a storyboard to help us make the design concept more intuitive and clearer.
Link: https://github.com/deco3500-2019/Apple_Pen/issues/20

# Medium Fidelity Prototype Development

### Invision Prototype

We created components of the prototype by using Invision and Adobe Photoshop.

### Why we decided not to use it to do the test.
* The main purpose of our concept is to let users use our website simply.
* The way of interaction should be real-time and concise.
* Students can know their results for the questions immediately. They should answer the questions step by step.
We made it too complicated to use.
* Our final concept is more like an applet. It is short and sweet.
* We considered that if we used this Invision Prototype to test our participants, the result might be inaccurate. Because the design didn't meet the demand for our concept.
* Therefore, we chose to rebuild a more concise prototype by using Figma and used this prototype to do the evaluation activity.

Please click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/8

### Figma Prototype 

After group discussion, we built a prototype in students' version by using Figma. In this version, the graphic design is more simple and clearer and consistent with the final product we expect to build. The quiz interaction in students' screen has the abilities below:
* Waiting for questions released by the teacher;
* Checking questions;
* Selecting answer;
* Time limitation notification;
* Receiving feedback on the answers.

#### Problems & Solutions
Problems in the bar chart of the ranking page.

Solutions:
Sent an email to Mr. Seb Zuloag for help.

This is the feedback from Mr. Seb Zuloaga:

https://deco3500-2019.slack.com/files/UL2TXCXK4/FP8011FPV/index.js?origin_team=TKWQTN6HK

# Testing Session 

In the testing session, we want to test the operation flow and functionality of the website and get feedback about the UI design, website structure, and user experience.

### Aim 
By conducting the testing, we aim to test the usability of the technique of the website by observing the interaction between the user and the interface. We also aim to build a bridge between the user and developer, the user and the app in the first stage, which encourages communication and comes up with more creative ideas.

### Methods
* Observation

We observe the testing process and write down the observation notes, including the efficiency of the user completed the task, the fluency of the user navigates the app, the emotion of the user during the process, etc.

* TAM

After users complete three tasks, we asked the users to complete a TAM. It is used to get feedback from the user about the functionality, practicality, and effectivity. Through the TAM, it helps us to view the feedback more efficiently and synthetically.

* Benchmark

One person from our group who is familiar with the prototype will be the expert. The user will need to complete one round of puzzle games and find a description of the corresponding location.

Following data will be recorded:

a) Time to complete

b) Record error count

Multiple tests needed. ( 4 minimum)

The data will be recorded in a spreadsheet and will create a box and whisker based on the data we collect.

* Interview

We also gave the user a short interview based on their testing performance and the TAM result. Other questions can be included:

1. What features on our website impressed you the most?
2. What new features you think can be added to the website to make it user-friendly?
3. Do you find any features which are meaningless that can be possibly deleted?
4. Which step confused you the most? Do you have suggestions for your confusion?

These open questions aim to get further user experience according to the testing process.

# Evaluation 

### Analysis Raw Data

We test 4 people in total to let them do 2 tasks and interview after doing tasks.
(Based on the raw material from the testing #18 )

#### Origin Prototype:

#### Waiting Page
![Imgur](https://i.imgur.com/lARhfSBm.png) 

During the task, two of the participants clicking the screen on the “quiz loading” page and they explained in the interview that the text of "Quiz Loading" makes them confused since they felt it like this is more like the system is loading the quiz. However, when students on this page, the lecturer is explaining or teaching in the lecture. In other words, the lecturer has not released a new question at that moment. In this case, we decide to change the "Quiz Loading" to **"Focus on class now please"**.

#### Quiz Page

![Imgur](https://i.imgur.com/ds2o1gRm.png) ![Imgur](https://i.imgur.com/5FGmOqVm.png)

Three participants kept clicking the screen after selecting an answer which is not the step of completing the tasks. The waiting time after the selection of the answer makes them feel confused and have no idea about how much time left for answering after they knew the waiting time is the time limit for answering the question. So we will let the time countdown dynamic shows the remaining time in the final prototype. 

#### Scoreboard

![Imgur](https://i.imgur.com/OcKylTLm.png)

One of them asked a really good question that we have not realized before which is about the number of majors in the scoreboard. If there are more than 4 majors, it can be hard to view the chart on the mobile phone. In this case, we are going to only show the top three major in the end. Moreover, an additional personal ranking or score being shown on this page will be more motivated for them to engage in the class. 

#### Class Finish Notification

![Imgur](https://i.imgur.com/BWJThQ8m.png)

First, one of the participants thought the button for checking the scoreboard is not obvious enough. And after our group discussion, we decided to remove this page and lecturer telling students the class is over instead.

### Result 

In the evaluation process, we analyze the raw data, including the observation, interview, and TAM result. We do a little bit of change to make our application suitable. For example, the text on the loading page, we change it from "Quiz loading......" to "Focus on class now please", etc. The reason why we do this change is most of the participants felt confused about the text. It causes the misunderstanding that it is the system delay. Also, users advised that they want to have access to personal scores too. Based on the feedback, we adjust our interface. 

Please click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/17

# Develop Alternatives
![Login Page](https://user-images.githubusercontent.com/49197891/67073545-aeceff80-f1ca-11e9-83b9-be8de8dd5df6.png)
![Ranking Page](https://user-images.githubusercontent.com/49197891/67073548-af679600-f1ca-11e9-979e-123ad911c505.png)

Please click the link below for more details on the poster.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/19

https://github.com/deco3500-2019/Apple_Pen/issues/13

# High Fidelity Prototype

The key feature of this prototype is communicating between teacher and student. That means we need to create a link between the teacher's page and the student's page. This is a fully functioned prototype. The prototype was developed mainly for androids and laptops, so the UI might differ slightly on some mobile devices. It should be fairly consistent on all laptops using chrome.
 
Please click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Final-Prototype/_edit

https://github.com/deco3500-2019/Apple_Pen/issues/11

https://github.com/deco3500-2019/Apple_Pen/issues/16

# Poster

![Imgur](https://i.imgur.com/kZ4peZTm.jpg)
https://github.com/deco3500-2019/Apple_Pen/wiki/Conference-Poster

# Summary

During the whole process, the solution we offer is an application called “Quiz Room”. This application consists of a client part & the most part. The teacher can edit and send questions through the host part, and then the student will receive the questions and can answer it through the client part. The feedback will return to the host part and when the session closed by the teacher, the student will receive their final result.