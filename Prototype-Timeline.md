### Day #0: Wednesday, June 18th
RFQ is issued.

### Day #1: Thursday, June 18th

**Authorization for Prototype**  
Line management authorizes a product manager to assemble a team and create a prototype for submission. ([See the email granting authorization and accountability](https://github.com/deleidos/prototype-20150626/blob/master/docs/archive/authorization.txt))

**Team Notified**  
In the afternoon, the product manager notified members of the team to finish tasks and clear their schedule (as much as possible) for meeting on Friday to kickoff the prototype.

### Day #2: Friday, June 19th

**Assembly of Multidisciplinary and Collaborative Team**  
A subset of the Leidos DigitalEdge Team, consisting of a product manager, technical architect, agile coach, interaction designer, front-end web developer, back-end developer and devops engineer, were assembled on Friday afternoon. 

The technical architect presented options for the prototype given the data available on openFDA and the known timeline for delivery of the prototype. A preliminary architecture was created.
![](https://raw.githubusercontent.com/deleidos/prototype-20150626/master/docs/archive/whiteboard-drawing_20150619.JPG) 
  
The interaction designer proposed the following GUI mockup:
![](https://raw.githubusercontent.com/deleidos/prototype-20150626/master/docs/archive/prototype-gui-mockup1.png)

Given this architecture and proposed GUI, the team discussed the prototype and populated tasks into VersionOne.
![](https://raw.githubusercontent.com/deleidos/prototype-20150626/master/docs/archive/versionone-tasks-screencapture-20150619.jpg)

### Day #3: Monday, June 22nd
  
**Ground Work**  
The day was mostly spent performing groundwork for the prototype. The Team met mid-day to review progress and update the plan for the next 24 hours. (This was in addition to other non-prototype projects the team was juggling)  

### Day #4: Tuesday, June 23rd

**Meeting with People**  

**Continuous Integration Stood-up**  
Jenkins was stoodup to poll the repository, and perform builds and unit tests.

### Day #5: Wednesday, June 24th

**Continuous Deployment Stood-up**  
Jenkins was configured to build and deploy the containerized software to the running EC2 instance using an Ansible playbook.

### Day #6: Thursday, June 25th

**Meeting again with the People**  
The product manager and interaction designer met again with the "People" to show them the latest version of the prototype and get feedback for further refinements.  

A slightly different layout was discussed to better utilize real estate in different responsive modes. Also, scope was narrowed for Friday to focus on making the GUI stable for rendering data, and looking to make it more interactive the following week.

### Day #7: Friday, June 26th

**Code Coverage**  
The DevOps environment was configured to calculate code coverage, and also converted to HTTPS to protect password logins.

**Version 1.0 Tagged**  
While the submission date was changed to Wednesday, the team still tagged the repository at 1:50pm to show progress to date relative to the original deadline.

**Usability Testing**  
Usability testing was conducted with the summer interns. Issues identified were entered into the issues page on GitHub for prioritization and workoff.
