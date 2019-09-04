# Introduction
We are team Apple Pen. With this project we will in the span of five weeks try to create a mobile and social technology solution in a specified problem domain. We have in advance selected our problem domain and done a fair amount of background research which has helped us to explicitly define the domain and to some extent understand the context and the user requirements. This has allowed us to generate an idea of a potential design solution to the domain. We emphasize that this project is **not** about trying to solve the domain, but rather trough academic research methods, prototyping and user testing we want to gain a further understanding of the context and our users. That is, in short, in this project we will build a prototype and iterate on it to better understand our domain and its users.

# Domain/Problem Space
Our selected domain became: “Learning in classrooms”. We will look at how mobile and social technologies can facilitate and improve interactions and engagement among students and teachers in a classroom setting.

Based on our own previous experiences we generally agreed that for the most part, the technologies used in the classroom usually consists of chalk blackboard or simple slideware (e.g. powerpoint), which, for us at least, often becomes quite dull. And unless the teacher actively encourages students to engage in interacting with each other, whether it be asking open questions or forming groups to do problem solving, etc. (which can also be socially intimidating for some individuals), there isn’t really too much interactions going on in a classroom. So we decided to dig a little deeper into this, finding out if there is data that supports our suspicions, what effect interactions has on learning and if there exists such solutions - what worked and what didn’t?
# Previous research
## Domain Research done by pairs
### PG0111 - Technology in the classroom
This background basically functioned as the base in defining our domain because it provided a good overview over key finding and considerations when dealing with technology in classrooms.

The most interesting findings where:
- That even though Powerpoints aren’t the most revolutionizing in terms of technology - when done right, the addition of colors, pictures and sound makes it a productive pedological approach
- People remember about 75% of what they see, hear AND do simultaneously - Full engagement is key
- Students that lack pedagogical technologies are creatively inferior than the ones who don't.
- Effectiveness of used technology is greatly determined by willingness and engagement of the teacher as well as the implementation
- Presenting course material in unique and/or dynamic ways engages the students
### PG0114 - Digital Distraction in Higher Education
Highlights that digital devices are extremely prominent students daily lives, but this in turn has also provided new opportunities for students to be distracted in the classroom by social media, games, and the Internet. This tells us that there could be an opportunity for software on mobile platforms since the use of mobile computing in the classroom is both obiquitous and a widespread interest for.
- The external and open Internet may be harmful to students’ attention. Because redundant and irrelevant task information from Internet can be a crucial and major distractor for students. [1]
Therefore, only focus on one task at one time to make sure that students can only get one environmental stimulus, especially information stimulus, is significant for helping students concentrate on their primary tasks. [1]
- People are impacted by their social community. Students are worried about to miss some important information from their social connection. They are not only distracted by their own but also distracted by other students’ behaviors.[2]
- Students need some constraints and pressure to help them concentrate on their primary tasks. Note-taking is a good way to help students focus on their class. Time pressure also can be a useful solution to regularize students’ behaviors.[1][2]
- Fresh things can catch students’ eyes. Students will be attracted by creative teaching content and forms. [2]
- Network limitation is another crucial way for helping students avoid being distracted. Block applications or set gateway on students’ digital devices while having classes can help them reduce exposure to redundant information. [2]



## Papers/existing solutions
### Interactive polling with TurningPoint questions [2]
Students can answer questions online in a real-time system. Therefore, instructors can supervise their answers, which brings some pressure to students. 
### Making only lecture outlines available as digital notes [2]  
Students can only see the outlines without the details, which give them a hint that they will miss the important information if they don’t pay attention to the class. 

### Twitter in the classroom[3]
Elaborates the difficulties and importance of interactions in the classroom in order to enhance engagement and ultimately academic performance. Also outlines some previous efforts on technological solutions to the domain, what worked and what didn’t. These include:
- The use of clickers to respond to questions in the lecture. Effectively engages students more than without, **but** there was no measurable learning improvement and there are equipment costs, in terms of both time and money, associated which makes deployment in large classrooms hard.
- Using twitter as a platform for asking questions(the suggested solution from the paper). Effectively took advantage of the distributed presence of smartphones. Survey results showed that the scheme which consists of teacher presenting and students engaging/interacting with their phone screens effectively engages and improves student learning. The main issues identified were the assumption that everyone has a twitter account and that there are some people who are reluctant to make one.

### Evaluation of computer tools for idea generation and team formation in project-based learning [4] 
The article discusses the idea generation and team formation. It introduces two computer tools – Creativity Connector which is a social network tool to connects users who wish to participate in common project; Wikideas which helps to facilitate the generation of ideas in groups. To form creative teams, Creativity Connector makes use of the rating values assigned by each user to different ideas in Wikideas. With these values, the tool calculates the affinity between participants so that two participants who have similarly rated the same ideas will have a high affinity.

Finding:

A higher affinity of ability, ideas, and personality of team members can maximize the team cooperation efficiency and improve the affinity between team members. 
### Five Ways Teachers Can Use—and Create—Augmented Reality Experiences[5]
Educators are constantly challenged to find ways to keep students’ attention in class when, outside of school, their world is full of all kinds of highly compelling and visually stimulating media. Many educators find that gamifying learning keeps students engaged.

For example,  BreakoutEDU is an educational game platform that includes a curated set of physical materials—think padlocks, boxes and invisible ink—and activities across a wide range of subjects and grade levels. Students might sort images annotated with letters by the state of matter (solid, liquid, or gas), for instance, revealing a secret code word that gets them one step closer to the goal. BreakoutEDU is a physical game platform, requiring a significant amount of planning and manual configuration—setting combinations locks, writing clues on hint cards, hiding clues around the classroom—and then supervising the activity as the teams go about their gameplay.
# Design Opportunity / Concept
## QuizRoom
### Concept: Turn the lecture/classroom into a quiz session!

The lecture will proceed as normal, but the teacher can surprise interrupt the class by prompting a question related to what has previously been said. The question can be posted verbally and/or on some platform. The students will trough some mobile device recieve a notification(vibration?) that lets them quickly access and answer the question. A scoring system will keep track of the students score during the lecture and a high score will be maintained, introducing a game element to the concept and thereby a sense of achievement. Lecture continuous as normal after a certain time limit until a new question is prompted. Can be used to facilitate teachers need to track the progress of the class, mark attendance, quiz performance, individually and as a class. Maybe players can (If they want) make profiles which are customizable, achieve prizes(customizable) and badges and achieve rankings based on their performance. The design of the concept will make good use of colors, animations and sound to better engage the participants
### Key Aspects
- The solution will preferably be light-weight in terms of setting up/preparing/executing questions and answers. This requirement is identified by looking at the existing solution "Kahoot.it" which relatively takes a lot of time to prepare (i.e before class starts). We would like to have something that could enable questions "on-the-go" if the teacher would suddenly feel the need for it.
### Users Audience
The solution is aimed for high school and university lectures where paper [1] identified that in these large(r) types of classrooms effective interaction between students and lecturers is hard. More specifically in the types of lectures where course material is delivered as a presentation, i.e. the teacher talks and students usually just listens for the entire lecture. In this type of audience the use of mobile devices is also highly present, as mentioned earlier. 

# Plan of Work

<img width="693" alt="Screen Shot 2019-09-03 at 11 07 20" src="https://user-images.githubusercontent.com/54489989/64149387-2b9b5980-ce69-11e9-87bd-9952d8936b01.png">

### Research: 

-	Based on the domain area, we will conduct more research on the existing solutions such as Kahoot, CSCW software or even Google document. It provides us the insights that what our concept is different from them and what we can modify or improve to better meet the requirements of our target audiences. 
-	Several Qualitative/ quantitative research methods will be conducted aims to gather information from users. We will conduct methods such as interview, focus groups or observation based on our target audience and further investigate their experience in class. The problem area of the research process will be focused on the lecture content engagement for both students and the teaching staff. 

### Analysis:

-	Based in the data we collect from the research, we can analyze the establish requirements. We can use an affinity diagram which can group our large amount of data into themes and come out key insights. Also, we can conduct brainstorming methods such as SCAMPER/Five whys which can broaden our insights and find out more possibilities. After the analysis process, we will develop our initial design based on the insights and user requirements. 

### Initial design: 

-	Persona
-	Storyboard
-	Sitemap

### Prototype:

-	First iteration: 

Design and build: 

For the first prototype, we will develop a low-fidelity prototype or using existing software to testing one or part of main features. It will mainly focus on the user experience with the interaction instead of the UI design of our concept. 

Testing: 

For the first prototype testing, we will conduct basic testing method such as observation, notes taking, TAM and interview. We can gain feedback from the intuitive user expression/feedback. 
-	Second iteration:

Design and build: 

Based on the evaluating outcome from the first prototype testing, we will develop a high-fidelity prototype based on the alternatives. It can be web-based which can fully simulate the execution and feedback to build an interaction process. 

Testing: 

The second prototype testing will test both UX and UI design. Methods such as Think aloud and Pluralistic walkthrough can be applied. 

# Team

### Jun Jiang

- Strengths & Weaknesses:

In general, I have relatively strong capacities in design. Because I have a background in film production.(I have been studying film production for four years.) So I think I am good at pictures, videos, and audio. These may be helpful for this project. However, my ability to programming is relatively lacking, but not that weakness. It is not very hard for me to help the programmer in our team to build this project.

- Aspirations & Goals:

Through this project, I hope I can deeply understand the meaning of social and mobile. And gain more experiences of programming. I hope this project can inspire me thinking and solving problems from different point of view. Most important thing is have a good friendship between our team numbers.  

### Jenny Li

- Strengths & Weaknesses:

I am good at design and UX testing. Based on the skills learned from previous courses, I have solid skills with the research method and prototype testing method. 
However, I am not good at coding especially JavaScript as it is important for web development. 

- Aspirations & Goals:

Through the design iteration, I hope that I can practice and improve my UX design skills. From each design lifecycle, I hope that I can work with the team and develop high-quality alternatives based on the prototype testing and members' analysis process. 

### Nian Liu

- Strengths & Weaknesses:

I have media, advertisement and planning undergraduate background. I watched a lot of creative advertisement cases in my undergraduate period. I had two and a half years of work experience about new media operation, game program planning, video editing, and mobile game promotion planning. My previous school tasks and jobs required me to think critically and creatively. I understand the importance of user-centered service. And I am good at editing pictures and videos by using Adobe Photoshop and Adobe Premiere. These skills may be useful for our further project. However, I lack programming skills. I only learned Python in the last semester. But I begin to have the basic understanding of the programming languages. I can have a good communication with our programmer.

- Aspirations & Goals:

This domain is my initial domain that I am interested in. I want to explore that how far we can go with this domain. Also, through this project, I hope that I can learn more programming skills and expand my mind by connecting with different thoughts and background culture. I want to practice my UX design skills and improve my communication ability.

   
# SCORE Analysis
-------Anna-------