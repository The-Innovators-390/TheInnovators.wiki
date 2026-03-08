# Usability testing

The purpose of our usability test is to measure whether or not the application's user interface (UI) and user experience (UX) are in line with real-world interactions so that the product will be easy to use, fast and accessible. Instead of depending upon user comments about an application, a usability study tests the application by using structured, task-based methods to see how the application's logical workflow is used and where users become "stuck" because of the way the application works. In addition to obtaining qualitative information on how users interacted with the application as well as quantitative performance information (e.g., time to complete tasks), we can isolate specific design elements that caused obstacles to completing the tasks. Thus, through empirical studies, we are able to make data-driven decisions regarding optimizing the UI during future sprints and thereby reduce the learning curve for the ultimate user as well as increase the use of the overall platform.

# Metrics

The Smartlook SDK provides us with both qualitative and quantitative metrics to assess the usability of the application's interface. The session playback is a qualitative tool that allows for a frame-by-frame review of how users navigate and interact with the application in order to find where friction exists (i.e. areas of the application where users experience difficulty). We use quantitative methods to track task completion rates through a defined funnel process, which measures the percentage of users who complete their task from start to finish. Additionally, rage clicks and user errors serve as additional quantitative metrics to gauge UI frustrations and/or logical bugs. Lastly, heat maps allow us to aggregate all the touch data on the screen to provide an aggregate view of what parts of the screen are being used most often. This will help ensure that the primary call to actions are located in the user's natural interaction zones.

# Tools 

In the search for a usability test tool set, my team initially targeted solutions that provided native React Native support and low-latency data synchronization. After researching the industry standard platforms (LogRocket and FullStory), which required premium access for recording, or the trial versions were too short for our project timeline.
Ultimately, we chose Smartlook Analytics due to its free tier options that were ideal for a student-run project (it has a session limit of 3000/month at no charge). The high session cap is important to us since we have 11 members on our team, and it will allow us to do an extensive amount of internal debugging, along with several rounds of participant testing, before there is a risk of having to stop collecting data mid-sprint. Additionally, Smartlook has a "retroactive" data model; this allows us to create events and funnels from existing session recordings without having to redeploy new code each time we want to add another metric.

# User group characteristics/Load characteristics

The test users were approximately ten in number, with the majority being in the range of 19-25 years old, which is consistent with our target audience's "digital native". They have an equal representation of males and females, and all have high levels of technical expertise in relation to mobile-first applications. Although they are a convenience sample of students at a university, they are representative of the end-user population for whom we will design — young adults who desire an easy-to-navigate interface and quick task completion times. Testing was also performed using multiple Android devices (mid-tier to flagship) to ensure the Smartlook SDK and the application user interface remained responsive as a function of various processor speeds and capabilities.


# Below are the results for our usability testing using Smartlook

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/2c265811-30a0-42e4-958c-a5521871aa8d" />

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/eb550a64-4f8b-47c9-812a-d142ae410b9e" />

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/7c4d971b-4585-458a-858b-4b13085f91ea" />


 
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/b232ae19-9c6f-4b6e-a6d5-afba06b5cb09" />


