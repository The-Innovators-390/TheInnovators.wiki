# Usability testing
The purpose of our usability test is to measure whether or not the application's user interface (UI) and user experience (UX) are in line with real-world ld interactions so that the product will be easy to use, fast and accessible. Instead of depending upon user comments about an application, a usability study tests the application by using structured, task-based methods to see how the application's logical workflow is used and where users become "stuck" because of the way the application works. In addition to obtaining qualitative information on how users interacted with the application as well as quantitative performance information (e.g., time to complete tasks), we can isolate specific design elements that caused obstacles to completing the tasks. Thus, through empirical studies, we are able to make data-driven decisions regarding optimizing the UI during future sprints and thereby reduce the learning curve for the ultimate user as well as increase the use of the overall platform.

# Metrics
The Smartlook SDK provides us with both qualitative and quantitative metrics to assess the usability of the application's interface. The session playback is a qualitative tool that allows for a frame-by-frame review of how users navigate and interact with the application in order to find where friction exists (i.e. areas of the application where users experience difficulty). We use quantitative methods to track task completion rates through a defined funnel process, which measures the percentage of users who complete their task from start to finish. Additionally, rage clicks and user errors serve as additional quantitative metrics to gauge UI frustrations and/or logical bugs. Lastly, heat maps allow us to aggregate all the touch data on the screen to provide an aggregate view of what parts of the screen are being used most often. This will help ensure that the primary call to actions are located in the user's natural interaction zones.

# Tools
In the search for a usability test tool set, my team initially targeted solutions that provided native React Native support and low-latency data synchronization. After researching the industry standard platforms (LogRocket and FullStory), which required premium access for recording, or the trial versions were too short for our project timeline. Ultimately, we chose Smartlook Analytics due to its free tier options that were ideal for a student-run project (it has a session limit of 3000/month at no charge). The high session cap is important to us since we have 11 members on our team, and it will allow us to do an extensive amount of internal debugging, along with several rounds of participant testing, before there is a risk of having to stop collecting data mid-sprint. Additionally, Smartlook has a "retroactive" data model; this allows us to create events and funnels from existing session recordings without having to redeploy new code each time we want to add another metric.

# User group characteristics/Load characteristics

The research was conducted with ten team members, each of whom tested the application with three family members, resulting in a total of 30 sessions. The participants ranged in age from young adults to individuals in their 40s and 50s, providing a broader range of user perspectives. While the 30 sessions allowed for more diverse feedback from end users, testing on personal home devices also ensured a consistent testing environment across sessions.


# The task that were asked during testing along with the results : 

## Task 1: Find out the shortest walking distance from LB building to LS 

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/ccd82ef8-f6ee-4abd-886a-962360c89435" /><br>
Remark: task done successfully 

## Task 2: View available routes to the building where your next class is located.

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/c7f9e1a6-f76a-4972-b7e9-96c263ee31c9" />

<br>

<img width="200" height="500" alt="image" src="https://github.com/user-attachments/assets/03c9033c-53e6-4012-b7f4-3979d8a70704" />

Remark: Users clicked on the back button instead of the blue icon to get the direction to next class <br>
Ui fix : make the get direction to class button more specific 

<br>

## Task 3: Find the shuttle schedule by selecting the Hall Building as the starting point and the VL Building as the destination, then identify the available departure times.


<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/94df172a-ce43-41a7-b9d8-583dba206089" />
<br>
Remark: task done successfully 


## Task 4: search for the "Hall Building" and open its details.

The tasks were presented sequentially; however, at the start of Task 4, users experienced confusion when attempting to access the search bar, as they were unable to remove or bypass the “Get Directions” icon.
<br>
<img width="200" height="500" alt="image" src="https://github.com/user-attachments/assets/4a167b9f-28b2-4390-961e-17970d30319b" />

Average Time taken between tasks 3 and 4:  70 sec 

Ui fix:  a button to remove the get direction icon
<br>
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/2e9b29fd-b3af-4f04-b18b-c49db734cec5" />


Remark: the task itself was done successfully, but there was confusion at the start of the task, leading to UI fix
<br>


<br>
** Summary of results** <br>
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/384c3899-df76-45d2-bfc1-bb3baee6e01c" />

<br>
other heatmaps
<br>
<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/7c0420e8-af6c-4409-8a23-ffe0b4f7141b" />
<img width="200" height="500" alt="image" src="https://github.com/user-attachments/assets/b0e894d0-2037-447c-9f88-d28f3f7762a0" />


## The UI fixes made :
Fixed the UI bug so that the "Get Directions" icon now includes an "X" button to remove it. Also updated "Get Directions" to use a button-style component to avoid confusing users.<br>
<img width="276" height="619" alt="image" src="https://github.com/user-attachments/assets/72897a22-a7a0-4af8-bf08-59aa3182df66" />
<img width="274" height="622" alt="image" src="https://github.com/user-attachments/assets/16194def-85e6-4afd-8ba9-e04170966535" />

