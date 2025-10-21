# Project Backlog

<img width="1120" height="593" alt="Backlog" src="https://github.com/user-attachments/assets/69aa1fa0-e34d-4687-ab76-faffad01272a" />

# Sprint Reviews and Retrospectives

---

## Sprint 1  

### Review  
The team made solid progress on the foundation of the project. We successfully requested and received the initial dataset from NS. The scope of the project was defined, as well as the research questions we want to answer. The GitHub repository was set up to ensure smooth collaboration. In parallel, the team analyzed the sample data and drafted the introduction and methodology sections.  

### Retrospective  
- **What went well:** Good collaboration and a clear project scope were established. GitHub was set up successfully, and the team aligned on research questions.  
- **What could be improved:** Some delays occurred in aligning work within the team. More frequent check-ins could have improved coordination.  
- **Next steps:** Analyze the data received and research how to conduct further analysis.  

---

## Sprint 2  

### Review  
We updated and completed the backlog to ensure adequate team collaboration for the rest of the project. Data cleaning and validation steps were carried out on the dataset given by NS, and additional necessary data was requested. First sample visualizations were created based on sample data, and we agreed on the required visualizations needed for the complete dataset. At this stage, we also researched possible machine learning models, and the team decided to proceed with **Linear Regression** and **Gradient Boost** as the primary models for the analysis.  

### Retrospective  
- **What went well:** The backlog was kept up to date, and first visualizations helped validate our research questions. Selection of ML models gave the team a clear technical direction.  
- **What could be improved:** .  
- **Next steps:** Begin cleaning the complete dataset, start implementing the ML models, and prepare for the midterm check (Assignment 2).  


## Sprint 3

### Review

The team met with NS to discuss the project’s direction and clarify the next steps. Based on the meeting, it was agreed that the initial focus would be on train delays rather than broader disruptions, particularly emphasizing small delays. Integrating the disruption data of trains into the main dataset was not fully acheived, but the NS team gave recommendation on how to move forward.

In parallel, progress continued on the machine learning implementation, focusing on Linear Regression and Gradient Boosted Trees, as discussed with NS. The team also explored the potential inclusion of event and weather data to test the robustness of the models, in a later stage. The discussion about balancing positive and negative effects in passenger count was noted for further exploration.

### Retrospective

- **What went well:** The meeting with NS provided valuable feedback and alignment on priorities. The team refined its focus and clarified the modelling strategy. Improved communication and more frequent meetings have significantly enhanced coordination and decision-making.

- **What could be improved:** Data integration between disruption, event, and weather sources remains complex and needs careful handling. Further clarity is needed on how to quantify and separate positive versus negative contributing factors.

- **Next steps:** Finalize integration of the disruption and status data. Begin model training using the cleaned dataset with Linear Regression and Gradient Boosted Trees. Explore the addition of event and weather data as extra features for model validation. Continue maintaining regular communication with NS to ensure alignment.
---

# Group Meetings

### 17/09/2025
- Setup of the GitHub repository 
- Discussion about project scope, goals, and target variables 
- Identification of relevant features 
- Data needs and sources (NS + open data) 
- Exchange with NS to obtain the full dataset 
- Small graphical explorations 
- Definition of performance assessment strategy
- Identification of constraints and risks

### 23/09/2025 

- Sprint 1 review was conducted
- Task were assigned for next sprint

### 30/09/2025 

- Sprint 2 review was conducted
- ML models were selected
- Data visualizations on sample were discussed
- Data visualization to be expanded to whole data set
- Set up presentation for midterm check
- Task were assigned for next sprint

### 06/10/2025

- Prepare for midterm presentation
- Discuss what will be presented 
- Discuss questions for NS 

### 07/10/2025

- Project progress presentation at NS
- Recommendation to focus on delays, not so much on major events or weather
- Try to separate effects of people who want to take another train from those who board the next train
- Try to integrate disruptions to main data set by looking at infrastructure used
- Gradient Boosted Trees was determined to be an interesting choice for the ML model

### 10/10/2025

- Challenges with disruption data set persist, help will be asked from TA and NS
- Effects of delays was visualized, but no trend could be determined
- Effects of delays will be analyzed separate for Sprinter and Intercity trains
- Gradient Boosted Trees algorithm to be developed

### 13/10/2025 

- Preparation for the meeting tomorrow with the teaching team
- Review of the Linear Regression code 
- Cleaning of our files
- Discussion about improving some data visualizations 

### 14/10/2025

- Outcome of midterm check was discussed
- Retrospective about working process
- Professor feedback: do not use neural networks, involve TA and NS more
- To do: Combine all work into a single codebase, add weather data, conduct feature engineering on ML models

### 17/10/2025

- TA's input regarding ML Model
- Add feature "cancelation within last hour"
- Remove features that don't add value
- Train model only with delayed data
- Improve delay impact visualization, select what to show

### 21/10/2025

- Ask NS about their model, what variables take into account, look for dependant feature
- Categorize disruptions
- Feature combination
- Separate data between IC and sprinter
- Look at specific disruption behaviour
- Include shap importance of variables
- Conduct parameter tuning
