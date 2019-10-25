The prototype was developed mainly for androids and laptop, so the UI might differ slightly on some mobile devices. It should be fairly consistent on all laptops using chrome.


# Installation

1. Make sure you have node and npm installed. A simple check can be done in the terminal by running "node -v"
2. Clone the repo to your computer
3. Inside the newly cloned repo, do "npm install" in your terminal.
4. From the same directory run "node server/server.js"
5. The server should now be running on your local machine and serving content through your local IP address (localhost in your browser window.) on port 4000. I.e. type "localhost:4000" in your browser to see if it shows you the login page. You can access the login page on your phone by typing "192.168.1.8:4000" in your phones browser.

# How to use it
## The teachers Interface
Is accessible through "localhost:4000/host". The resulting screen should be this:
<img width="1209" alt="Skjermbilde 2019-10-25 kl  11 02 25" src="https://user-images.githubusercontent.com/25436721/67535981-580c7d00-f718-11e9-8d3a-e04f186a22fb.png">

Opening this window effectively starts a new quiz session. Students are now able to join the session. When students join, the participants counter starts incrementing. If you close the tab, it stops the session and students are shown the results of the quiz session. After a refresh they will see that they have been logged out.

To post a question to the participants, simply follow the steps in the interface and click "Post". After the time limit you set (plus a little margin to collect answers) you will be redirected to the result screen:
<img width="1209" alt="Skjermbilde 2019-10-25 kl  11 21 06" src="https://user-images.githubusercontent.com/25436721/67536247-90608b00-f719-11e9-8b77-c10282e73f41.png">

This image shows that you have posted two questions. The newest question will always be shown as the most right bar. Out of the one participants, on the first question no one answered correctly (shown by the lack of a blue bar) and on the second question one person answered correctly (shown be the green bar reaching 1.0).

To post a new question simply click the back button and redo the firs steps.
