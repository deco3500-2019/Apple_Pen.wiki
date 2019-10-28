
# Design Concept

Based on the domain we choose and research we did, we generated our design concept: Quiz Room . Teachers will post questions on the web-based user interface that is part of the application. The students will receive and answer the quiz questions through an app on their mobile devices, which makes up the second part of the application. A scoring system will keep track of the student’s scores during the lecture and calculate the top three majors’ scores and show it on a scoreboard when the teacher terminates the quiz session. Questions can be made and posted at any time throughout the lecture. Each question is axccompinied by a time limit, which enhances the game-feel of the application. It can also be used to facilitate teachers’ need a to track the progress of the class, mark attendance, quiz performance, individually and as a class. 
 
# Literature Review

Further investigation of problem domain through reading current academic literature, we found following factors that effect active participation in large class. 
1. Even though PowerPoint are not the most revolutionising in terms of technology —- When done right, the addition of colours, pictures and sound makes it a productive pedological approach. 
2. People remember about 75% of what they see, hear and do simultaneously —- full engagement is key. 
3. Student that lack pedagogical technologies are creatively inferior that the ones who do not. 
4. Effectiveness of used technology is greatly determined bu willingness and engagement of the teacher as well as the implementation. 
5. Presenting course material in unique and dynamic ways engages the students. 
6. Highlights that digital devices are extremely prominent students daily lives, but this in turn has also provided new opportunities for students to be distracted in the classroom by social media, game, and the internet. 

And also, there are existing solutions which included in literature that can potentially solve this problem.
1. Interactive polling with TurningPoint questions.
2. Making only lecture outlines available as digital notes. 
3. Twitter in the classroom. 
4. Evaluation of computer tools for idea generation and team formation in project-based learning. 
5. BreakoutEDU is an educational gam platform which is full fo all kinds of highly compelling and visually simulating media. 

Pleaser click the link below for more details about the process of literature review.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/2

# Interview

We conducted interview which aims to investigate the real feedback and advice from our target user group. 

To construct interviews we must look at general design considerations (accross key interaction design, CSCW, emotional design issues) which is compounded by manifistation and genre specific issues to understand what considerations we must identify and understand with our research methods. Below are some relevant considerations that might be helpful for constructing specific research methods, e.g. interviews.
1. People/groups/multi-user
2. CSCW Considerations
3. Context 
4. Privacy/Security
5. Technology
7. Social
8. Mobile
9. Mobile Social
10. Pursuasive computing

### Result

In the process of interview, we found that it is a common phenomenon for college students to not participate pr inactive participate into the lecture because of theorical work is much more that practical work which further lead to interest losing and distraction. Also we asked about the opinion and feedback on existing in-class technology such as Kahoot. These feedback can help us to absorb the advantages and avoid the disadvantages on our design. 

Pleaser click the link below for more details about the process of interview.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/1

# Card Sorting & Generate Ideas & Establish Requirements

In order to find some insights from the feedbacks we received from interviewee . we analize our raw data and write each of them on a card . And then do card sorting on workshop in order to find relationship between datas . In this step we start generating specific ideas for our application we want to test . Including ideas on the technologies we want to use, user interfaces, potential interaction flows and key functions that our application might have . 

### Process 

![WechatIMG239](https://user-images.githubusercontent.com/54489989/66455968-9b77b200-eaaf-11e9-8958-1f767293ef69.jpeg)
![Requirements](https://user-images.githubusercontent.com/25436721/65656400-1928d000-e063-11e9-8401-9cca6391d24f.jpg)

Pleaser click the link below for more details of this process.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/3

https://github.com/deco3500-2019/Apple_Pen/issues/4

### Result

Most important core component of our system:
The ability to connect between a lecturer device and student device - Everyone connects to the lecturer -> Lecturer device is a locally hosted server which every student device connects to (clients). (Maybe node can be used for this?) Storing data can be done with simple JSON files since its just for prototyping purposes.

First theme identified from users: Game element, competition

1. Idea: Have a scoreboard at the end of each lecture
2. Idea: The ability to create ranking groups, e.g rankings within a major, program etc -> introduces an additional element of comptetition, i.e between groups and within users of that group.
3. Public ranking boards only show "fake" names that a user can choose -> users can be anonimous and the game is still "chill"
4. Quick answers are rewarded
5. After each question display you position on the scoreboard, and the number of people that have answered this question (real time update while answering -> people will feel stressed to answer more quickly)
6. Each question have a time limit

Second identified: Anonymity
1. Public ranking boards only show "fake" names that a user can choose -> users can be anonimous and the game is still "chill"

Second identified: Response
1. Users will know if they answered correctly or not after the time limit on each question is over -> Because appriciated immidiate response and can compare progress on curriculum

User habits with technologies:
1. Teachers require easy setup and accesibility and students always bring laptops and phones -> We are going to use a web app. Users like this aspect of kahoot.
# Design Tool
Based on the feedback of the interview and the card sorting result, we have gained some essential insights from our research. We have already confirmed our design concept for the Quiz Room and set our target users as high school students, college students, and lecturers. Then, we created three different personas for different user groups and set two possible scenarios for our design (including one fringe scenario). We also drew a storyboard to help us make the design concept more intuitive and clearer.
## Persona
### Persona 1:
![Persona-1](https://user-images.githubusercontent.com/49197891/67645747-209b0c00-f976-11e9-8edb-dea8ecc2434b.png)
### Persona 2:
![Persona-2](https://user-images.githubusercontent.com/49197891/67645750-27c21a00-f976-11e9-8e16-3cf9d164eab8.png)
### Persona 3:
![Persona-3](https://user-images.githubusercontent.com/49197891/67645758-2c86ce00-f976-11e9-954f-cf5cc27c8425.png)

## Scenario
### Scenario 1:
Elijah is an international student from China. This is his first time to study abroad. He can feel the language barrier everywhere. When he attends the lecture class, he cannot focus on what the lecturer says because he cannot understand very well. He prefers to read the learning material by himself. Therefore, after attending the lecture class several times, he decides to watch the lecture recording at home. He considers that watching recordings can help him understand the knowledge better. He can listen to one sentence one more time if he doesn’t understand it. But he is distracted by other things easily at home. He can’t help checking his phone while watching the video. The recording is long and boring for him. He cannot finish all the videos at home alone. But he doesn’t want to attend the lecture, either. Because he thinks it is a waste of time as well. He wants to find a good way to help him improve study efficiency.
One day, his classmate tells him that the lecturer starts to use an application called Quiz Room. This application can enhance students’ engagement. He feels curious and attends the lecture again. 
After listening to the lecturer 20 minutes, Elijah feels boring again. At that time, the lecturer let students open the Quiz Room and login with their usernames. Their major information has been stored in this application. The lecturer releases a choice question and set a 10 second time limit. This question is about the knowledge they have learned just now. Elijah can answer the question simply and gain the feedback immediately after 10 seconds. He also can know his ranking position among the different majors. He gets the correct answer and has a sense of achievement. In the rest time, Elijah can focus on the lecture more intently. He wants to gain a better ranking and maintain a good result in the Quiz Room.
It is the first time that Elijah feels excited about the lecture class. Quiz Room has aroused his desire for victory. He continues to attend the lecture class after this time. Even though sometimes he still doesn’t understand the lecturer quite well, he starts to consult with the people around him rather than doing nothing. Each time he wants to check his phone, it will remind him of the Quiz Room. He thinks this application has helped him to enhance his enthusiasm for study. He is happy that the lecturer has found a good way for students.

### Scenario 2 (fringe scenario):
Jane is a high school student in Brisbane. She is distracted by her phone easily. She cannot help checking her phone during the class. Especially the big lecture class. She thinks the content of the learning material is boring. She prefers to talk with her friends rather than sitting there and listening to the lecturer. Therefore, her grade is low and she wants to have a better learning experience in the class.
One day, the lecturer let students download an application called Quiz Room. She thinks it is another attempt by the teacher. She still cannot concentrate on the course content. She still feels boring with the teacher’s voice. When the lecturer let them open the Quiz Room and answer the question, she clicks an answer randomly. Then she gets the wrong answer feedback. She doesn’t care about the ranking. Since this quiz won’t impact her final score, she doesn’t treat it seriously and thinks it is a normal quiz as usual. 
The rest of the time, Jane prefers to ask her friend and get the correct answer rather than listening to the lecturer. Even though the Quiz Room has helped her to remember some correct answers about the questions, she still wants to learn knowledge in a more interesting way.

## Storyboard
![storyboard](https://user-images.githubusercontent.com/49197891/67650233-edfa0f00-f987-11e9-8c4c-49250b3c7db6.png)

Link: https://github.com/deco3500-2019/Apple_Pen/issues/20

# Stand Up (Week 9)

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Sprint-1-Stand-Up-(Week-9)

# Medium Fidelity Prototype Development

### Invision Prototype

We created components of the prototype by using Invision and Adobe Photoshop.

### Why we decided not to use it to do the test.
* The main purpose of our concept is to let users use our website simply.
* The way of interaction should be real-time and concise.
* Students can know their results for the questions immediately. They should answer the questions step by step.
We made it too complicated to use.
* Our final concept is more like an applet. It is short and sweet.
* We considered that if we used this Invision Prototype to test our participants, the result might be inaccurate. Because the design didn't meet the demand of our concept.
* Therefore, we chose to rebuild a more concise prototype by using Figma and used this prototype to do the evaluation activity.

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/8

### Figma Prototype 

After group discussion, we built a prototype in students' version by using Figma. In this version, the graphic design is more simple and clearer and consistent with the final product we expect to build. The quiz interaction in students' screen has the abilities below:
* Waiting for questions released by teacher;
* Checking questions;
* Selecting answer;
* Time limitation notification;
* Receiving feedback of the answers.

#### Problems & Solutions
Problems in bar chart of the ranking page.

Solutions:
Sent an email to Mr. Seb Zuloag for help.

This is the feedback from Mr. Seb Zuloaga:

https://deco3500-2019.slack.com/files/UL2TXCXK4/FP8011FPV/index.js?origin_team=TKWQTN6HK

### Result
![Login Page](https://user-images.githubusercontent.com/49197891/67073545-aeceff80-f1ca-11e9-83b9-be8de8dd5df6.png)
![Ranking Page](https://user-images.githubusercontent.com/49197891/67073548-af679600-f1ca-11e9-979e-123ad911c505.png)

Pleaser click the link below for more details on the poster.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/19

https://github.com/deco3500-2019/Apple_Pen/issues/13


# Testing Session 

In the testing session, we want to test about the operation flow and functionality of the website, and get the feedback about the UI design, website structure and user experience.

### Aim 
By conducting the testing, we aim to test the usability of the technique of the website by observe the interaction between the user and the interface. We also aim to build a bridge between the user and developer, the user and the app in the first stage, which encourage the communication and come up more creative ideas.

### Methods
* Observation

We observe the testing process and write down the observation notes , including the efficiency of user completed the task, the fluency of user navigates the app, the emotion of user during the process, etc.

* TAM

After users complete three tasks, we asked the users to complete a TAM. It is used to get the feedback from user about the functionality, practicality and effectivity. Through the TAM, it helps us to view the feedback more efficiently and synthetically.

* Benchmark

One person from our group who is familiar with the prototype will be the expert. The user will need to complete one round of puzzle game and find the description about the corresponding location.

Following data will be recorded:

a) Time to complete

b) Record error count

Multiple tests needed. ( 4 minimum)

The data will be recorded in a spreadsheet and will create a box and whisker based on the data we collect.

* Interview

We also gave the user a short interview based on their testing performance and the TAM result. Other questions can be included:

1. What features in our website impressed you the most?
2. What new features you think can be add into the website to make it user friendly?
3. Do you find any features which is meaningless that can be possibly delete?
4. Which step confused you the most? Do you have suggestions for your confusion?

These open questions aim to getting the further user experience according to the testing process.

### Result

#### User A：
  | Task A | Task B
-- | -- | --
Time to complete | 50s | 53s
Error click | 2 | 0
Notes | • Keep click the screen on the “quiz loading” page • Feel confused after choosing the answer | • Say that the “quiz loading” page looks like the system delay
Interview | • The text on “quiz loading” page can be replaced with “Please focus on class” • UI design is simple and clear • Do not feel confused within the process • Should inform that the quizzes will be given mark and ranked base on majors at the beginning • Can also have personal ranking and score, it will make user more motivated. • Majors ranking may lead to inactive participation

#### User B：
  | Task A | Task B
-- | -- | --
Time to complete | 20s | 48s
Error click | 3 | 15
Notes | • Click on the “quiz loading” page 2 times and slide 1 time | • Keep sliding the screen on “quiz loading” page • Feel confused and bored for waiting • Click on the “Quiz room” bar trying to find scoreboard • Think that the “Scoreboard” is a individual feature that can be found whenever on pages
Interview | • UI design is simple  • Too much waiting, the feedback is too slow  • Have no idea about how much time left for answering • May miss the chance to check the quiz in time. It may cause that miss the quiz or not enough time for answering • The button for check the scoreboard is not obvious enough • Can add some reminder such as the countdown bar • Can include the personal scores on quiz answer page

#### User C：
  | Task A | Task B
-- | -- | --
Time to complete | 20s | 49s
Error click | 2 | 1
Notes | • Click the screen again on the after choosing the answer | ???
Interview | • Think the  “quiz loading” page is the system delay  • “Quiz loading” page does not make her feel good since it let her feel like the system is broken • UI design is simple and clear • It may cause the problem for viewing the scoreboard if there are too much majors in one lecture • Want to see the dynamic change of the data ( score )

#### User D：
  | Task A | Task B
-- | -- | --
Time to complete | 25s | 44s
Error click | 5 | 3
Notes | • Click the screen again on the after choosing the answer | • Click the screen again on the after choosing the answer
Interview | • UI design is simple and visualized • The feedback after execution is too slow • Do not know what is the score formula and major’s specific score

TAM Table
![Imgur](https://i.imgur.com/4hLV59g.png)

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/18

https://github.com/deco3500-2019/Apple_Pen/issues/10

# Evaluation 

### Analysis Raw Data

We test 4 people in total to let them do 2 tasks and interview after doing tasks.
(Based on the raw material from the testing #18 )

#### Origin Prototype:

#### Waiting Page
![Imgur](https://i.imgur.com/lARhfSBm.png) 

During the task, two of the participants clicking the screen on the “quiz loading” page and they explained in the interview that the text of "Quiz Loading" makes them confused since they felt it like this is more like the system is loading the quiz. However, when students in this page, lecturer is explaining or teaching in lecture. In another word, lecturer has not released a new question at that moment. In this case, we decide to change the "Quiz Loading" to **"Focus on class now please"**.

#### Quiz Page

![Imgur](https://i.imgur.com/ds2o1gRm.png) ![Imgur](https://i.imgur.com/5FGmOqVm.png)

There are three participants kept clicking the screen after selecting an answer which is not the step of completing the tasks. The waiting time after selection of the answer makes them feel confused and have no idea about how much time left for answering after they knew the waiting time is the time limit for answering the question. So we will let the time countdown dynamic shows the remaining time in the final prototype. 

#### Scoreboard

![Imgur](https://i.imgur.com/OcKylTLm.png)

One of them asked a really good question that we have not realised before which is about the amount of the majors in the scoreboard. If there are more than 4 majors, it can be hard to view the chart on the mobile phone. In this case, we are going to only show the top three major in the end. Moreover, an additional personal ranking or score being shown in this page will be more motivated for them to engage in the class. 

#### Class Finish Notification

![Imgur](https://i.imgur.com/BWJThQ8m.png)

First, one of the participants thought the button for checking the scoreboard is not obvious enough. And after our group discussion, we decided to remove this page and lecturer telling students the class is over instead.

### Result 

In the evaluation process, we analyse the raw data, including the observation, interview and TAM result . We do a little bit change to make our application suitable. For example, the text on the loading page, we change it from "Quiz loading......" to "Focus on class now please" , etc. The reason why we do this change is most of participants felt confused about the text. It causes the misunderstanding that it is the system delay. Also, user advised that they want to have access to personal score too. Based on the feedback, we adjust our interface. 

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/issues/17

# Stand Up (Week 11)

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Sprint-2-Stand-Up-(Week-11)

# High Fidelity Prototype

The key feature of this prototype is communicate between between teacher and student. That means we need to create a link between teacher's page and student's page. This is a fully functioned prototype . The prototype was developed mainly for androids and laptop, so the UI might differ slightly on some mobile devices. It should be fairly consistent on all laptops using chrome.
 
Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Final-Prototype/_edit

https://github.com/deco3500-2019/Apple_Pen/issues/11

https://github.com/deco3500-2019/Apple_Pen/issues/16

# Summary

During the whole process, the solution we offer is an application called “Quiz Room”. Basically, this application consists of client part & host part. Teacher can edit and send questions through the host part, and then student will receive the questions and can answer it through the client part. The feedback will return to the host part and when the session closed by teacher, the student will receive their finally result.