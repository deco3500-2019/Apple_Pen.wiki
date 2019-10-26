
# Design Concept & Poster

Based on the domain we choose and individual research we did, we set up our design concept--Quiz Room . Teachers will post quizzes on the web-based terminal of the Quiz Room. The students will receive and answer the quiz through their mobile devices. A scoring system will keep tracking of the student’s scores during the lecture and calculate the top three majors’ scores and show on the scoreboard. Lecture continuous as normal after a specific time limit until a new question is prompted. It can be used to facilitate teachers’ need a to track the progress of the class, mark attendance, quiz performance, individually and as a class.

Pleaser click the link below for more details on the poster.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Conference-Poster

## Poster

![Social_poster](https://user-images.githubusercontent.com/54489989/67542013-61084900-f72e-11e9-816c-c285440ba67b.jpg) 

# Prototype - Related 

## Prototype Links

1. InVision Prototype: https://projects.invisionapp.com/prototype/ck1ofp6ug00pnhk01q0zf9rcs/play
2. Figma prototype used for the user testing in Week 11: https://www.figma.com/proto/jniZkKkOKAcr6rycUOIAYf/Quiz_room?node-id=1%3A2&scaling=scale-down
3. Final, proof of concept prototype as exhibited in the Week 13 showcase: https://github.com/deco3500-2019/Apple_Pen/wiki/Final-Prototype
 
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

### Potential Interview Questions

* Can you come to think of any type of technologies you have used in a lecture before?
* (To help - suggest asking:) What about kahoot.it, Google doc, twitter, open questions, solving problems on the blackboard/powerpoint (either individually or in groups), powerpoint in general, blackboard lecture, forums, google survey, etc.
* From the technologies used - and in general - Do you participate in them? If not, why? If you do, what motivates you to participate? (1, 2, 3)
* What do you think about them? Are they fun? Are they engaging? Do you think it helps you learn better? Why, why not?
* In what way and to what extent do you feel that your participation gets paid off? Who do you think benefits from it? (1, 2)
* Do you feel visible/valuable when participating? Do you think that is a good thing/appropriate? (6, 7)
* How easily are these technologies adopted in the lecture? E.g. time to set up, perform actions, and distribute results? Do you think they should be better? (10)
* To what extent do you think actions are represented in the system? How precise are they and do you feel that is appropriate? (16, 17)
* Do you feel like there is enough room to correct your errors? (18)
* What do you think about the responsiveness in these systems? Is it important? Why? (19)
* How do you recognize the virtual presence of the others and their actions in class? Is the level visibility appropriate? How does that affect you? (23-29)
* In these systems how much do you need to reveal about yourself and what do you think of it? Is it necessary? (37-40, 48-50). What do you usually respond?
* Do they allow for anonymity? What do you think about that? Does it help your interaction or demotivate it? (51 - 56)
* Do you bring laptops or phones or any other mobile devices for lectures? How much time do you spend on this kind of devices each during the lecture? Is the work your doing there relevant? (41, 42, 44)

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

# Stand Up (Week 9)

### Major Achievements in past 2 weeks
1. The collection of raw data
2. Setting up workflow on Github via issues for documentation purposes and tracking
3. Mapping out requirements for our project on a big piece of paper, 

### Individual contribution to above
1. Each person has on their own conducted research in forms of interviews
2. One person has also done more academic research, i.e. reading more papers on existing systems, 
3. Listing out design considerations we can form our interviews around and try to answers specific questions. 

### Next steps
1. Analyse data gathered from research.
2. Based on that, generate ideas/specifics on our system we want to test
3. Find way to test those ideas in cost effective way
4. Test.

### Individual Contribution for next steps
1. We will do several workshops where we as a group perform the above steps in order

### Concerns
1. Worried about progress during mid-sem.

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Sprint-1-Stand-Up-(Week-9)

# Medium Fidelity Prototype Development

### Invision Prototype

We created components of the prototype by using Invision and Adobe Photoshop.
![invision](https://user-images.githubusercontent.com/49197891/67074772-1b4afe00-f1cd-11e9-9364-a49be486e6a3.png)
![login Page Invision](https://user-images.githubusercontent.com/49197891/67075029-b47a1480-f1cd-11e9-99a0-cd22521c88be.png)
![different versions](https://user-images.githubusercontent.com/49197891/67075039-b93ec880-f1cd-11e9-9ef0-488ddbc8c360.png)
![Hover2](https://user-images.githubusercontent.com/49197891/67075050-bd6ae600-f1cd-11e9-9490-fcea4c796650.png)
![Teacher1](https://user-images.githubusercontent.com/49197891/67075174-fe62fa80-f1cd-11e9-895a-c972e9e760e6.png)
![Teacher2](https://user-images.githubusercontent.com/49197891/67075179-ff942780-f1cd-11e9-980c-95cf0fe8de33.png)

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

### Major Achievements in past 2 weeks

1. Generated specific ideas that we can prototype and test
2. Started developing user interface prototype for testing (using Figma)
3. started work on functional aspects. Coding in react and node.js (express). Enabling communication between a hosts (teacher) and clients (students) device.

### Individual contribution to above
1. Everyone participated in brainstorming/cardsorting session to come up with ideas
working seperately during the midsem on prototype

### Next steps
1. Test user interface prototype
2. Finish building the functional prototype based on feedback from user tests

### Individual Contribution for next steps
1. We will do several workshops where we as a group perform the above steps in order

### Concerns
1. We're behind schedule. Need help with structuring application.

Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Sprint-2-Stand-Up-(Week-11)

# High Fidelity Prototype

The key feature of this prototype is communicate between between teacher and student. That means we need to create a link between teacher's page and student's page. This is a fully functioned prototype . The prototype was developed mainly for androids and laptop, so the UI might differ slightly on some mobile devices. It should be fairly consistent on all laptops using chrome.

### Teachers Page Interface 

![Screen Shot 2019-10-14 at 18 42 18](https://user-images.githubusercontent.com/54164614/66747747-9c9e4a00-eec8-11e9-8a97-f2569251b364.png)
![Screen Shot 2019-10-14 at 18 42 58](https://user-images.githubusercontent.com/54164614/66747753-a0ca6780-eec8-11e9-89ef-2a367c4b1489.png)
![Screen Shot 2019-10-14 at 18 43 15](https://user-images.githubusercontent.com/54164614/66747759-a32cc180-eec8-11e9-8ebf-f62526d897b6.png)
![Screen Shot 2019-10-14 at 18 44 21](https://user-images.githubusercontent.com/54164614/66747761-a7f17580-eec8-11e9-8ac5-ecdd3a5266dd.png)

### Hot to use it 

It is accessible through "localhost:4000/host". The resulting screen should be this:
<img width="1209" alt="Skjermbilde 2019-10-25 kl  11 02 25" src="https://user-images.githubusercontent.com/25436721/67535981-580c7d00-f718-11e9-8d3a-e04f186a22fb.png">

Opening this window effectively starts a new quiz session. Students are now able to join the session. When students join, the participants counter starts incrementing. If you close the tab, it stops the session and students are shown the results of the quiz session. After a refresh they will see that they have been logged out.

To post a question to the participants, simply follow the steps in the interface and click "Post". After the time limit you set (plus a little margin to collect answers) you will be redirected to the result screen:
<img width="1209" alt="Skjermbilde 2019-10-25 kl  11 21 06" src="https://user-images.githubusercontent.com/25436721/67536247-90608b00-f719-11e9-8b77-c10282e73f41.png">

This image shows that you have posted two questions. The newest question will always be shown as the most right bar. Out of the one participants, on the first question no one answered correctly (shown by the lack of a blue bar) and on the second question one person answered correctly (shown be the green bar reaching 1.0).

To post a new question simply click the back button and redo the firs steps.

### Students Page Interface & How To Use 

Accessible to as the root url, i.e. "localhost:4000" or on your phone just "192.168.1.8:4000". This will greet you with the login screen:
![Screenshot_20191025-113443_Chrome](https://user-images.githubusercontent.com/25436721/67536737-f5b57b80-f71b-11e9-991f-497b6a665165.jpg)

If you try to login before the teacher has started the session, it will not respond. After a the teacher UI has been opened in a browser, the student can login and will be redirected to this page:
![Screenshot_20191025-113529_Chrome](https://user-images.githubusercontent.com/25436721/67536738-f5b57b80-f71b-11e9-884a-5b00a76574bc.jpg)
This is the Idle page, and is where the application listens for new questions. The screen encourages students to pay attention to class since there are currently no questions to be answered.

Using the teachers UI to create a new question where I ask about the students colour preference, they are greeted with this screen:
![Screenshot_20191025-113624_Chrome](https://user-images.githubusercontent.com/25436721/67536739-f64e1200-f71b-11e9-8880-f24e5633597b.jpg)

You can choose an answer by tapping one of the boxes:
![Screenshot_20191025-113636_Chrome](https://user-images.githubusercontent.com/25436721/67536740-f64e1200-f71b-11e9-9098-89e49a947d25.jpg)

After the timer goes out, you are shown the result of your answer:
![Screenshot_20191025-113643_Chrome](https://user-images.githubusercontent.com/25436721/67536742-f64e1200-f71b-11e9-9e05-99f3b6f5a69e.jpg)
After that, you are redirected to the Idle screen and the application stays there until either a new question is posed or the quiz is terminated.

When the quiz finishes, students are shown results from the session. You gain a 100 points per correctly answered question.
![Screenshot_20191025-113700_Chrome](https://user-images.githubusercontent.com/25436721/67536743-f6e6a880-f71b-11e9-9029-c02faa6adf53.jpg)
The chart shows the average score of some groups you might participate in. For example it might show that Interaction Design students had an average score of just below 60 in this session.
If you refresh from here, you will be redirected to the login page. 
 
Pleaser click the link below for more details.

Link: https://github.com/deco3500-2019/Apple_Pen/wiki/Final-Prototype/_edit

https://github.com/deco3500-2019/Apple_Pen/issues/11

https://github.com/deco3500-2019/Apple_Pen/issues/16



 
The key feature of our application is communicate between between teacher and student . That means we need to create a link between teacher's application and student's application . In order to solve this problem, we create a routes for both host and client . That is how to do it . 
https://github.com/deco3500-2019/Apple_Pen/issues/6

Another feature of our application is allow host post a question with answers and client will receive the question and answer it . The system will check client's choice and sent the results back to the host . In order to achieve this functionality, the question and answers should be stored on the server database . Here is the solution.
https://github.com/deco3500-2019/Apple_Pen/issues/7

As the project goes on, this solution may not a good idea when many users are accessing and overwriting to the same file . So that, we rewrite persistent data structure to cater for this situation. (https://github.com/deco3500-2019/Apple_Pen/issues/14)

We also need a method to maintaining json file for each new user entering the application.
(https://github.com/deco3500-2019/Apple_Pen/issues/9)

As we already found some solutions to achieve the main features of our application, it is time to focus on the interfaces of the application. At the beginning of this process, we suffer some obstacles because some of our team numbers are not good at react. So that, we find an online tutorial for them 
(https://reactjs.org/)
(https://material-ui.com/getting-started/usage/), they spend some time to learn it. After learning how to use react to build a webpage. Everyone design and develop at least one page of the application . In the developing process, we also have some environment issues . The solution of this problem is find a online sandbox to develop the webpage. (https://codesandbox.io/dashboard)

Before the testing process, we all compete our own work.
Including:
1. Teacher Screen(Frontend) -- https://github.com/deco3500-2019/Apple_Pen/issues/11
2. Teacher Screen-Result & Chart(Frontend) -- https://github.com/deco3500-2019/Apple_Pen/issues/16
3. Student Screen-Loin Page & Ranking Page(Frontend) -- https://github.com/deco3500-2019/Apple_Pen/issues/19
4. Student Screen-Quiz Interaction(Frontend) -- https://github.com/deco3500-2019/Apple_Pen/issues/13

Then we add functionalities into pages with methods I already mentioned at the start of this part . Basically, just create a link between teacher screen and student screen . For more details, please see links below.
1. Teachers Screen(Backend Functionality) -- https://github.com/deco3500-2019/Apple_Pen/issues/15
2. Student Screen(Backend functionality) -- https://github.com/deco3500-2019/Apple_Pen/issues/12

# Final Demonstration

In week 13, we test our final prototype on workshop, which is very successful. 

Here is the link of final prototype: https://github.com/deco3500-2019/Apple_Pen/wiki/Final-Prototype