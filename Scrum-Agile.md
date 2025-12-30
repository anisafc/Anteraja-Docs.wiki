# Improving Project Visibility and Work Item Traceability

Improving project visibility and work item traceability is about enhancing your ability to monitor, manage, and understand the progress, status, and details of tasks, features, and activities within a software development project. It involves making information more transparent, accessible, and understandable to all stakeholders involved. Here's a more detailed explanation of these concepts:

**Project Visibility**:
Project visibility refers to the ability of stakeholders, including team members, managers, customers, and other stakeholders, to have a clear and real-time view of what's happening in the project. This includes understanding the current status of work items, the progress being made, and any potential issues or delays. Improved project visibility involves making project-related information easily accessible, understandable, and up-to-date.

Key aspects of project visibility include:

- **Real-time Dashboards**: Using dashboards and reports to display key metrics, KPIs, and project status in a visual and easily digestible format. Azure DevOps provides customizable dashboards that allow you to track the metrics important to your project.

- **Transparency**: Ensuring that all relevant stakeholders have access to the information they need without unnecessary barriers. This can include sharing information about upcoming features, changes, releases, and overall progress.

- **Communication**: Promoting open and regular communication among team members and stakeholders to discuss progress, challenges, and updates. This can be facilitated through tools like comments, discussions, and chats.

- **Information Radiators**: Displaying project-related information on physical boards or digital displays visible to everyone, such as a Kanban board or a burn-down chart.

**Work Item Traceability**:
Work item traceability involves having a clear and well-defined connection between different stages of a work item's lifecycle. It means being able to trace a work item, like a user story or a bug, from its initial conception through to its completion and delivery. This traceability is essential for understanding the history, changes, and decisions made about each work item.

Key aspects of work item traceability include:

- **Linking and Relationships**: Establishing relationships between different work items, such as linking a user story to related tasks, bugs, test cases, and source code changes. Azure DevOps allows you to create these relationships, providing a clear trail of dependencies.

- **Change History**: Keeping a record of all changes made to a work item, including comments, attachments, and updates. This history helps in understanding why certain decisions were made and how the work item evolved over time.

- **Dependencies**: Identifying and managing dependencies between different work items. This helps in understanding how changes to one work item might impact others.

- **Impact Analysis**: Being able to analyze the potential impact of a change to one work item on other related work items. This is particularly important when planning changes or assessing risks.

In summary, improving project visibility and work item traceability involves using tools, processes, and communication strategies to ensure that everyone involved in a software development project has access to relevant information, can understand the status and progress of work items, and can easily trace the history and dependencies of each item. This leads to better collaboration, informed decision-making, more accurate planning, and ultimately, more successful project outcomes.

## Reduce Waste by Improving Project Visibility and Work Item Traceability

By improving project visibility and traceability, teams can make better-informed decisions, spot inefficiencies, and address waste more effectively. This ultimately leads to smoother project execution, faster delivery of value, and higher-quality software development. Tools like project management software, version control systems, issue tracking systems, and continuous integration/delivery pipelines can play a significant role in achieving these improvements.

Waste in a software development project refers to any activity, process, or resource that doesn't directly contribute to the value creation for the customer or the project's goals. Identifying and minimizing waste is a key principle of lean software development and agile methodologies. The concept of waste comes from the manufacturing world, particularly the Toyota Production System, and has been adapted to software development to improve efficiency and productivity.

#Type Of Waste
There are several types of waste in a software development project:

1. **Overproduction**: Creating more features, code, or documentation than what is actually needed by the customer. This can lead to increased complexity, longer development times, and unnecessary maintenance efforts.

2. **Waiting**: Delays caused by waiting for approvals, feedback, resources, or dependencies. Idle time of team members waiting for tasks to be completed can slow down the project's progress.

3. **Unnecessary Motion**: Excessive movement or effort in tasks due to poor organization, communication, or tooling. This can include manually copying and pasting data, searching for information, or navigating complex systems.

4. **Overprocessing**: Adding more complexity or functionality to a product than what the customer requires. This can result in higher development costs and longer time-to-market without delivering proportional value.

5. **Defects**: Errors, bugs, and issues that require rework. These can lead to wasted time, decreased quality, and customer dissatisfaction.

6. **Unused Talent**: Not utilizing the full skills and capabilities of team members. Assigning tasks that are below or above a team member's skill level can lead to inefficiency.

7. **Transportation**: Unnecessary movement of information, data, or code between different systems or teams. This can result in delays, miscommunication, and data loss.

8. **Inventory**: Having excessive work-in-progress (WIP) items that are not actively being worked on. This can lead to longer cycle times, increased complexity, and difficulty in managing priorities.

9. **Underutilized Features**: Developing features that are rarely or never used by customers. This can waste development effort and increase maintenance costs.

10. **Complexity**: Adding unnecessary complexity to the codebase, architecture, or design. This can make the system harder to understand, maintain, and extend.

11. **Manual Processes**: Performing tasks manually that could be automated. Manual processes can be error-prone and time-consuming.

12. **Lack of Communication**: Poor communication and collaboration among team members, leading to misunderstandings, duplicated efforts, and delays.

Minimizing these types of waste is crucial for optimizing the efficiency and effectiveness of a software development project. Agile methodologies such as Scrum and Kanban emphasize continuous improvement and iterative development to identify and address waste as early as possible. By focusing on delivering value to customers and reducing non-value-adding activities, teams can enhance their productivity and deliver higher quality software.

#Tracking KPI to Reduce Waste
Improving project visibility and work item traceability can help reduce several types of waste in a software development project. Here's a breakdown of Key Performance Indicators (KPIs) you can track to reduce the waste in software development by improving project visibility and work item traceability:

1. **Waiting**:
   - Cycle Time
   - Lead Time
   - Work-in-Progress (WIP)
   - Time in Queue (Time spent waiting for work items to be picked up)

2. **Unnecessary Motion**:
   - Communication Frequency
   - Task Completion Rate (Tasks completed without interruptions or excessive context switching)

3. **Defects**:
   - Defect Density
   - First-Time Pass Rate (Percentage of work items that pass testing without defects)

4. **Inventory**:
   - Work-in-Progress (WIP)
   - Cycle Time
   - Cumulative Flow Diagram (To visualize inventory levels at various stages)

5. **Transportation**:
   - Cumulative Flow Diagram (To identify handoffs and stages where transportation waste occurs)
   - Lead Time

6. **Lack of Communication**:
   - Communication Frequency
   - Task Completion Rate

7. **Underutilized Features**:
   - Feature Utilization Rate
   - Feature Lead Time (Time taken for a feature to be developed and delivered to customers)

8. **Complexity**:
   - Code Churn (Frequency and volume of code changes, which might indicate complexity-related rework)

Remember that some KPIs might overlap or provide insights into multiple types of waste. The key is to analyze these KPIs regularly, identify patterns, and use the insights gained to implement process improvements. By monitoring the appropriate KPIs, you can target the specific wastes that need attention, leading to more efficient and effective software development processes.

#Using Azure DevOps to Track Waste Reducing KPI
Azure DevOps provides a range of features and tools to help you track various metrics and measurements for your software development projects. Here's how you can obtain the measurements for the wastes mentioned earlier using Azure DevOps:

1. **Cycle Time and Lead Time**:
   - Use the Azure Boards module to create and manage work items (User Stories, Bugs, etc.).
   - Set up custom queries to track the start and end dates of work items.
   - Calculate the time difference between creation and completion to get cycle time.
   - Calculate the time difference between creation and the moment it's moved to the "Done" state to get lead time.

2. **Work-in-Progress (WIP)**:
   - Azure DevOps provides Kanban boards that visualize the flow of work items across different stages.
   - Limit the number of items allowed in each column to manage WIP limits effectively.

3. **Defect Density**:
   - Use Azure Test Plans to manage and track testing efforts.
   - Record defects found during testing and link them to relevant work items.
   - Calculate the ratio of defects to lines of code to get defect density.

4. **Cumulative Flow Diagram**:
   - Azure DevOps boards offer built-in cumulative flow diagrams that visualize work item flow over time.
   - This helps identify bottlenecks, idle time, and inventory waste.

5. **Communication Frequency**:
   - Use Azure DevOps to track comments, discussions, and updates on work items.
   - Regularly review the comment activity and discussion threads to gauge communication frequency.

6. **Feature Utilization Rate**:
   - This may require integration with analytics or customer usage data outside of Azure DevOps to track feature usage.

7. **Feature Lead Time**:
   - Track the time it takes for a feature work item to progress from creation to "Done."
   - Similar to cycle time and lead time calculations.

8. **Code Churn**:
   - Utilize Azure Repos for version control.
   - Monitor commit frequency and the volume of code changes in your repositories.

Remember that while many of these measurements can be obtained directly from Azure DevOps, some may require additional tools or integrations, especially for measuring factors outside of the development process (e.g., feature utilization rate). It's important to configure Azure DevOps to match your development workflow and create custom queries, dashboards, and reports that suit your needs. The Azure DevOps documentation and community resources can provide further guidance on setting up and utilizing these features effectively.

## Enhance Overall Process by Improving Project Visibility and Work Item Traceability

Improving project visibility and work item traceability in software development can lead to transforms the entire development process. It empowers teams to work more efficiently, make informed decisions, and deliver higher value to customers and stakeholders.

Some advantages include: 

1. **Faster Issue Resolution**: Clear traceability makes it easier to identify the root causes of issues, bugs, and defects. This speeds up the troubleshooting and resolution process, minimizing downtime and customer impact.

2. **Enhanced Collaboration**: Improved visibility fosters better collaboration among team members, stakeholders, and different departments. Everyone can easily access project information, reducing misunderstandings and ensuring everyone is on the same page.

3. **Confident Planning and Estimation**: With access to historical data and insights, teams can make more informed decisions during planning and estimation. This leads to more accurate predictions of project timelines, effort, and resource requirements.

4. **Risk Mitigation**: Traceability allows for better tracking of risks and their associated mitigations. Teams can proactively address potential issues and make informed decisions to avoid roadblocks.

5. **Higher Quality Deliverables**: Better visibility into work items helps in monitoring and maintaining quality standards. Teams can catch and rectify issues earlier, leading to higher-quality deliverables.

6. **Improved Customer Satisfaction**: When customers can see the progress of their requested features or changes, and when their feedback is incorporated promptly, they feel more engaged and satisfied with the development process.

7. **Adaptability to Change**: Improved visibility makes it easier to assess the impact of changes. When requirements or priorities shift, teams can quickly understand the consequences and adjust their plans accordingly.

8. **Continuous Improvement**: Access to historical data and metrics enables data-driven decision-making for process improvements. Teams can identify patterns, iterate on successful practices, and eliminate bottlenecks.

9. **Easier Auditing and Compliance**: Traceability is valuable for tracking changes and meeting compliance requirements. It provides an audit trail for who made what changes, when, and why.

10. **Effective Performance Management**: Managers can monitor team performance, identify areas for coaching or training, and recognize high-performing team members based on actual data.

11. **Transparency**: Transparency in development processes builds trust between teams and stakeholders. When stakeholders can see the progress and challenges, they feel more engaged and informed.

12. **Efficient Decision-Making**: With accurate and up-to-date information readily available, decision-making becomes more efficient and less prone to errors caused by incomplete or outdated data.

13. **Smoother Releases and Deployments**: Better visibility into work items and their status aids in coordinating releases and deployments. It reduces the likelihood of last-minute surprises and issues during these critical phases.

14. **Employee Satisfaction**: Clear visibility and traceability empower team members with the information they need to do their jobs effectively. This can lead to higher job satisfaction and motivation.

#Use Azure DevOps to Track Team Project KPI

Azure DevOps provides various features and tools to help you obtain the measurements for the benefits associated with improving project visibility and work item traceability. Here's how you can obtain these measurements using Azure DevOps:

1. **Faster Issue Resolution**:
   - Use Azure Boards to track and manage issues, bugs, and defects.
   - Measure the time it takes from issue creation to resolution using custom queries and work item history.

2. **Enhanced Collaboration**:
   - Monitor comments, discussions, and updates on work items in Azure DevOps.
   - Use the "Activity" feed to track collaboration and engagement levels.

3. **Confident Planning and Estimation**:
   - Use Azure Boards to create and manage work items, and track estimated vs. actual effort or time spent.
   - Analyze cycle time and lead time data to assess estimation accuracy.

4. **Risk Mitigation**:
   - Use Azure DevOps boards to track identified risks as work items.
   - Monitor the status and history of risk work items to assess response times.

5. **Higher Quality Deliverables**:
   - Use Azure Test Plans to manage testing efforts, record defects, and track regression testing.
   - Analyze defect detection rate and regression test pass rates.

6. **Improved Customer Satisfaction**:
   - Monitor the frequency and quality of customer feedback and how it's incorporated into work items.

7. **Adaptability to Change**:
   - Use Azure DevOps to track changes and their associated work items.
   - Analyze change impact assessment time using historical data.

8. **Continuous Improvement**:
   - Track process improvement efforts as work items in Azure DevOps.
   - Monitor the frequency and success of implementing process improvements.

9. **Easier Auditing and Compliance**:
   - Utilize Azure DevOps to track changes and maintain an audit trail of work item history.
   - Ensure that work items have proper comments and descriptions for transparency.

10. **Effective Performance Management**:
    - Use Azure DevOps to track team velocity and individual contributions.
    - Analyze team and individual performance metrics.

11. **Transparency**:
    - Monitor stakeholder engagement by tracking their interactions with work items and communication.

12. **Efficient Decision-Making**:
    - Track the time it takes to make critical decisions based on available data.
    - Monitor the accuracy of decisions made in relation to work item data.

13. **Smoother Releases and Deployments**:
    - Use Azure Pipelines to track the success rate of releases and deployments.
    - Analyze deployment frequency and success metrics.

14. **Employee Satisfaction**:
    - Employee engagement surveys or feedback can be collected and analyzed separately.

Remember that while many of these measurements can be obtained directly from Azure DevOps, some may require integration with other tools or systems to gather relevant data (e.g., employee satisfaction surveys). Configure Azure DevOps to match your workflow, set up custom queries, dashboards, and reports, and utilize Azure DevOps Analytics or Power BI for more in-depth analysis and visualization of your data. The Azure DevOps documentation and community resources can provide further guidance on using these features effectively.

------------

# Stakeholders Interests FAQ

Stakeholders play a critical role in guiding and overseeing software development projects. They often have a vested interest in the project's success and want to ensure that it aligns with their goals and expectations. Here are some typical questions that stakeholders might ask during various stages of a software development project:

**1. Project Initiation:**
- What is the project's purpose and scope?
- How does this project align with our organization's strategic goals?
- What are the expected outcomes and benefits of the project?
- Who are the key stakeholders and how will they be involved?
- What is the estimated budget and timeline for the project?

**2. Requirements Gathering:**
- What are the specific features and functionalities that will be developed?
- How will user needs and requirements be collected and prioritized?
- Are there any regulatory or compliance requirements that need to be considered?
- How will changes to requirements be managed and communicated?

**3. Design and Planning:**
- How will the software architecture be structured to meet the project goals?
- What technologies and tools will be used in the development process?
- How will the user interface and user experience be designed?
- Are there any potential risks or challenges in the design phase?

**4. Development Phase:**
- What is the progress of the development work?
- Are there any issues or roadblocks that need to be addressed?
- How will the development team ensure code quality and adherence to standards?
- Can we see demos or prototypes of the work in progress?

**5. Testing and Quality Assurance:**
- How is the testing process being conducted?
- What strategies are in place to ensure the software is reliable and free of critical bugs?
- How will user acceptance testing be carried out?
- Are there any performance or security testing measures being taken?

**6. Deployment and Release:**
- How will the software be deployed to production environments?
- What is the plan for managing the transition from development to production?
- What measures are in place to handle potential disruptions during deployment?
- How will updates and patches be managed post-release?

**7. Project Monitoring and Reporting:**
- How are project metrics and key performance indicators being tracked?
- Are we on track with the project timeline and budget?
- Have there been any delays or schedule changes?
- What are the current risks and issues, and how are they being mitigated?
- Can we receive regular progress reports or updates?
- What is the estimated completion date based on current progress?

**8. Communication and Stakeholder Engagement:**
- How are stakeholders being kept informed about the project's progress?
- What is the process for addressing stakeholder concerns or feedback?
- Are there any changes or updates to the project that stakeholders need to be aware of?
- How can stakeholders provide input and guidance throughout the project?

**9. Post-Implementation and Evaluation:**
- What metrics will be used to measure the success of the project post-implementation?
- How will user feedback and performance data be collected and analyzed?
- Are there any lessons learned or best practices that can be applied to future projects?
- What plans are in place for ongoing maintenance and support?

**10. Productivity:**
- How is team productivity being measured?
- Are there any productivity bottlenecks or challenges the team is facing?
- What is the status of work completed compared to the work planned for this sprint?
- What measures are in place to improve productivity or address productivity issues?
- What is the utilization rate of team member on the project?

**11. Project Efficiency:**
- Are we using our resources (time, budget, personnel) effectively?
- Is the project staying within the approved budget? If not, what are the reasons for the overruns?
- How well are project tasks and activities being executed in terms of time and effort?
- Are there any bottlenecks or process inefficiencies that are hindering progress?
- What measures are in place to streamline processes and workflows?
- Are we meeting project milestones and deadlines as planned? If not, what corrective actions are being taken?
- What to improve to enhance project efficiency?
- Is there a plan in place for risk management and mitigation to prevent potential disruptions to efficiency?

**12. Project Effectiveness:**

- Is the project meeting its objectives and delivering the intended value?
- Are stakeholders satisfied with the project's progress and results?
- Are project deliverables meeting quality standards and user expectations?
- Is the project aligning with the organization's strategic goals and priorities?
- How are changes in scope being managed to ensure they don't compromise project effectiveness?
- What feedback mechanisms are in place to gather input from end-users and stakeholders?
- Is the project adhering to regulatory and compliance requirements, where applicable?
- What lessons have been learned from previous projects to improve the effectiveness of this one?
- Is the project adaptable to changing circumstances and requirements to ensure long-term effectiveness?

-----

# Scrum Guide 

Ken Schwaber & Jeff Sutherland

The Definitive Guide to Scrum: The Rules of the Game

November 2020

**Purpose of the Scrum Guide**

We developed Scrum in the early 1990s. We wrote the first version of the Scrum Guide in 2010 to help people worldwide understand Scrum. We have evolved the Guide since then through small, functional updates. Together, we stand behind it.

The Scrum Guide contains the definition of Scrum. Each element of the framework serves a specific purpose that is essential to the overall value and results realized with Scrum. Changing the core design or ideas of Scrum, leaving out elements, or not following the rules of Scrum, covers up problems and limits the benefits of Scrum, potentially even rendering it useless.

We follow the growing use of Scrum within an ever-growing complex world. We are humbled to see Scrum being adopted in many domains holding essentially complex work, beyond software product development where Scrum has its roots. As Scrum’s use spreads, developers, researchers, analysts, scientists, and other specialists do the work. We use the word “developers” in Scrum not to exclude, but to simplify. If you get value from Scrum, consider yourself included.

As Scrum is being used, patterns, processes, and insights that fit the Scrum framework as described in this document, may be found, applied and devised. Their description is beyond the purpose of the Scrum Guide because they are context sensitive and differ widely between Scrum uses. Such tactics for using within the Scrum framework vary widely and are described elsewhere.

Ken Schwaber & Jeff Sutherland November 2020

© 2020 Ken Schwaber and Jeff Sutherland

This publication is offered for license under the Attribution Share-Alike license of Creative Commons, accessible at https://creativecommons.org/licenses/by-sa/4.0/legalcode and also described in summary form at https://creativecommons.org/licenses/by-sa/4.0/. By utilizing this Scrum Guide, you acknowledge and agree that you have read and agree to be bound by the terms of the Attribution

Share-Alike license of Creative Commons.

[[_TOC_]]

### Scrum Definition

Scrum is a lightweight framework that helps people, teams and organizations generate value through adaptive solutions for complex problems.

In a nutshell, Scrum requires a Scrum Master to foster an environment where:

1.  A Product Owner orders the work for a complex problem into a Product Backlog.
2.  The Scrum Team turns a selection of the work into an Increment of value during a Sprint.
3.  The Scrum Team and its stakeholders inspect the results and adjust for the next Sprint. 4. *Repeat*

Scrum is simple. Try it as is and determine if its philosophy, theory, and structure help to achieve goals and create value. The Scrum framework is purposefully incomplete, only defining the parts required to implement Scrum theory. Scrum is built upon by the collective intelligence of the people using it. Rather than provide people with detailed instructions, the rules of Scrum guide their relationships and interactions.

Various processes, techniques and methods can be employed within the framework. Scrum wraps around existing practices or renders them unnecessary. Scrum makes visible the relative efficacy of current management, environment, and work techniques, so that improvements can be made.

## Scrum Theory

Scrum is founded on empiricism and lean thinking. Empiricism asserts that knowledge comes from experience and making decisions based on what is observed. Lean thinking reduces waste and focuses on the essentials.

Scrum employs an iterative, incremental approach to optimize predictability and to control risk. Scrum engages groups of people who collectively have all the skills and expertise to do the work and share or acquire such skills as needed.

Scrum combines four formal events for inspection and adaptation within a containing event, the Sprint. These events work because they implement the empirical Scrum pillars of transparency, inspection, and adaptation.

### Transparency

The emergent process and work must be visible to those performing the work as well as those receiving the work. With Scrum, important decisions are based on the perceived state of its three formal artifacts.

Artifacts that have low transparency can lead to decisions that diminish value and increase risk.

Transparency enables inspection. Inspection without transparency is misleading and wasteful.

### Inspection

The Scrum artifacts and the progress toward agreed goals must be inspected frequently and diligently to detect potentially undesirable variances or problems. To help with inspection, Scrum provides cadence in the form of its five events.

Inspection enables adaptation. Inspection without adaptation is considered pointless. Scrum events are designed to provoke change.

### Adaptation

If any aspects of a process deviate outside acceptable limits or if the resulting product is unacceptable, the process being applied or the materials being produced must be adjusted. The adjustment must be made as soon as possible to minimize further deviation.

Adaptation becomes more difficult when the people involved are not empowered or self-managing. A Scrum Team is expected to adapt the moment it learns anything new through inspection.

## Scrum Values

Successful use of Scrum depends on people becoming more proficient in living five values:

**Commitment, Focus, Openness, Respect, and Courage**

The Scrum Team commits to achieving its goals and to supporting each other. Their primary focus is on the work of the Sprint to make the best possible progress toward these goals. The Scrum Team and its stakeholders are open about the work and the challenges. Scrum Team members respect each other to be capable, independent people, and are respected as such by the people with whom they work. The Scrum Team members have the courage to do the right thing, to work on tough problems.

These values give direction to the Scrum Team with regard to their work, actions, and behavior. The decisions that are made, the steps taken, and the way Scrum is used should reinforce these values, not diminish or undermine them. The Scrum Team members learn and explore the values as they work with the Scrum events and artifacts. When these values are embodied by the Scrum Team and the people they work with, the empirical Scrum pillars of transparency, inspection, and adaptation come to life building trust.

## Scrum Team

The fundamental unit of Scrum is a small team of people, a Scrum Team. The Scrum Team consists of one Scrum Master, one Product Owner, and Developers. Within a Scrum Team, there are no sub-teams or hierarchies. It is a cohesive unit of professionals focused on one objective at a time, the Product Goal.

Scrum Teams are cross-functional, meaning the members have all the skills necessary to create value each Sprint. They are also self-managing, meaning they internally decide who does what, when, and how.

The Scrum Team is small enough to remain nimble and large enough to complete significant work within a Sprint, typically 10 or fewer people. In general, we have found that smaller teams communicate better and are more productive. If Scrum Teams become too large, they should consider reorganizing into multiple cohesive Scrum Teams, each focused on the same product. Therefore, they should share the same Product Goal, Product Backlog, and Product Owner.

The Scrum Team is responsible for all product-related activities from stakeholder collaboration, verification, maintenance, operation, experimentation, research and development, and anything else that might be required. They are structured and empowered by the organization to manage their own work. Working in Sprints at a sustainable pace improves the Scrum Team’s focus and consistency.

The entire Scrum Team is accountable for creating a valuable, useful Increment every Sprint. Scrum defines three specific accountabilities within the Scrum Team: the Developers, the Product Owner, and the Scrum Master.

### Developers

Developers are the people in the Scrum Team that are committed to creating any aspect of a usable Increment each Sprint.

The specific skills needed by the Developers are often broad and will vary with the domain of work. However, the Developers are always accountable for:

-   Creating a plan for the Sprint, the Sprint Backlog;
-   Instilling quality by adhering to a Definition of Done; ● Adapting their plan each day toward the Sprint Goal; and, ● Holding each other accountable as professionals.

### Product Owner

The Product Owner is accountable for maximizing the value of the product resulting from the work of the Scrum Team. How this is done may vary widely across organizations, Scrum Teams, and individuals.

The Product Owner is also accountable for effective Product Backlog management, which includes:

-   Developing and explicitly communicating the Product Goal;
-   Creating and clearly communicating Product Backlog items;
-   Ordering Product Backlog items; and,
-   Ensuring that the Product Backlog is transparent, visible and understood.

The Product Owner may do the above work or may delegate the responsibility to others. Regardless, the Product Owner remains accountable.

For Product Owners to succeed, the entire organization must respect their decisions. These decisions are visible in the content and ordering of the Product Backlog, and through the inspectable Increment at the Sprint Review.

The Product Owner is one person, not a committee. The Product Owner may represent the needs of many stakeholders in the Product Backlog. Those wanting to change the Product Backlog can do so by trying to convince the Product Owner.

### Scrum Master

The Scrum Master is accountable for establishing Scrum as defined in the Scrum Guide. They do this by helping everyone understand Scrum theory and practice, both within the Scrum Team and the organization.

The Scrum Master is accountable for the Scrum Team’s effectiveness. They do this by enabling the Scrum Team to improve its practices, within the Scrum framework.

Scrum Masters are true leaders who serve the Scrum Team and the larger organization.

The Scrum Master serves the Scrum Team in several ways, including:

-   Coaching the team members in self-management and cross-functionality;
-   Helping the Scrum Team focus on creating high-value Increments that meet the Definition of Done;
-   Causing the removal of impediments to the Scrum Team’s progress; and,
-   Ensuring that all Scrum events take place and are positive, productive, and kept within the timebox.

The Scrum Master serves the Product Owner in several ways, including:

-   Helping find techniques for effective Product Goal definition and Product Backlog management;
-   Helping the Scrum Team understand the need for clear and concise Product Backlog items; ● Helping establish empirical product planning for a complex environment; and, ● Facilitating stakeholder collaboration as requested or needed.

The Scrum Master serves the organization in several ways, including:

-   Leading, training, and coaching the organization in its Scrum adoption;
-   Planning and advising Scrum implementations within the organization;
-   Helping employees and stakeholders understand and enact an empirical approach for complex work; and,
-   Removing barriers between stakeholders and Scrum Teams.

## Scrum Events

The Sprint is a container for all other events. Each event in Scrum is a formal opportunity to inspect and adapt Scrum artifacts. These events are specifically designed to enable the transparency required. Failure to operate any events as prescribed results in lost opportunities to inspect and adapt. Events are used in Scrum to create regularity and to minimize the need for meetings not defined in Scrum. Optimally, all events are held at the same time and place to reduce complexity.

### The Sprint

Sprints are the heartbeat of Scrum, where ideas are turned into value.

They are fixed length events of one month or less to create consistency. A new Sprint starts immediately after the conclusion of the previous Sprint.

All the work necessary to achieve the Product Goal, including Sprint Planning, Daily Scrums, Sprint Review, and Sprint Retrospective, happen within Sprints.

During the Sprint:

-   No changes are made that would endanger the Sprint Goal;
-   Quality does not decrease;
-   The Product Backlog is refined as needed; and,
-   Scope may be clarified and renegotiated with the Product Owner as more is learned.

Sprints enable predictability by ensuring inspection and adaptation of progress toward a Product Goal at least every calendar month. When a Sprint’s horizon is too long the Sprint Goal may become invalid, complexity may rise, and risk may increase. Shorter Sprints can be employed to generate more learning cycles and limit risk of cost and effort to a smaller time frame. Each Sprint may be considered a short project.

Various practices exist to forecast progress, like burn-downs, burn-ups, or cumulative flows. While proven useful, these do not replace the importance of empiricism. In complex environments, what will happen is unknown. Only what has already happened may be used for forward-looking decision making.

A Sprint could be cancelled if the Sprint Goal becomes obsolete. Only the Product Owner has the authority to cancel the Sprint.

### Sprint Planning

Sprint Planning initiates the Sprint by laying out the work to be performed for the Sprint. This resulting plan is created by the collaborative work of the entire Scrum Team.

The Product Owner ensures that attendees are prepared to discuss the most important Product Backlog items and how they map to the Product Goal. The Scrum Team may also invite other people to attend Sprint Planning to provide advice.

Sprint Planning addresses the following topics:

Topic One: Why is this Sprint valuable?

The Product Owner proposes how the product could increase its value and utility in the current Sprint. The whole Scrum Team then collaborates to define a Sprint Goal that communicates why the Sprint is valuable to stakeholders. The Sprint Goal must be finalized prior to the end of Sprint Planning.

Topic Two: What can be Done this Sprint?

Through discussion with the Product Owner, the Developers select items from the Product Backlog to include in the current Sprint. The Scrum Team may refine these items during this process, which increases understanding and confidence.

Selecting how much can be completed within a Sprint may be challenging. However, the more the Developers know about their past performance, their upcoming capacity, and their Definition of Done, the more confident they will be in their Sprint forecasts.

Topic Three: How will the chosen work get done?

For each selected Product Backlog item, the Developers plan the work necessary to create an Increment that meets the Definition of Done. This is often done by decomposing Product Backlog items into smaller work items of one day or less. How this is done is at the sole discretion of the Developers. No one else tells them how to turn Product Backlog items into Increments of value.

The Sprint Goal, the Product Backlog items selected for the Sprint, plus the plan for delivering them are together referred to as the Sprint Backlog.

Sprint Planning is timeboxed to a maximum of eight hours for a one-month Sprint. For shorter Sprints, the event is usually shorter.

### Daily Scrum

The purpose of the Daily Scrum is to inspect progress toward the Sprint Goal and adapt the Sprint Backlog as necessary, adjusting the upcoming planned work.

The Daily Scrum is a 15-minute event for the Developers of the Scrum Team. To reduce complexity, it is held at the same time and place every working day of the Sprint. If the Product Owner or Scrum Master are actively working on items in the Sprint Backlog, they participate as Developers.

The Developers can select whatever structure and techniques they want, as long as their Daily Scrum focuses on progress toward the Sprint Goal and produces an actionable plan for the next day of work. This creates focus and improves self-management.

Daily Scrums improve communications, identify impediments, promote quick decision-making, and consequently eliminate the need for other meetings.

The Daily Scrum is not the only time Developers are allowed to adjust their plan. They often meet throughout the day for more detailed discussions about adapting or re-planning the rest of the Sprint’s work.

### Sprint Review

The purpose of the Sprint Review is to inspect the outcome of the Sprint and determine future adaptations. The Scrum Team presents the results of their work to key stakeholders and progress toward the Product Goal is discussed.

During the event, the Scrum Team and stakeholders review what was accomplished in the Sprint and what has changed in their environment. Based on this information, attendees collaborate on what to do next. The Product Backlog may also be adjusted to meet new opportunities. The Sprint Review is a working session and the Scrum Team should avoid limiting it to a presentation.

The Sprint Review is the second to last event of the Sprint and is timeboxed to a maximum of four hours for a one-month Sprint. For shorter Sprints, the event is usually shorter.

### Sprint Retrospective

The purpose of the Sprint Retrospective is to plan ways to increase quality and effectiveness.

The Scrum Team inspects how the last Sprint went with regards to individuals, interactions, processes, tools, and their Definition of Done. Inspected elements often vary with the domain of work.

Assumptions that led them astray are identified and their origins explored. The Scrum Team discusses what went well during the Sprint, what problems it encountered, and how those problems were (or were not) solved.

The Scrum Team identifies the most helpful changes to improve its effectiveness. The most impactful improvements are addressed as soon as possible. They may even be added to the Sprint Backlog for the next Sprint.

The Sprint Retrospective concludes the Sprint. It is timeboxed to a maximum of three hours for a onemonth Sprint. For shorter Sprints, the event is usually shorter.

## Scrum Artifacts

Scrum’s artifacts represent work or value. They are designed to maximize transparency of key information. Thus, everyone inspecting them has the same basis for adaptation.

Each artifact contains a commitment to ensure it provides information that enhances transparency and focus against which progress can be measured:

-   For the Product Backlog it is the Product Goal.
-   For the Sprint Backlog it is the Sprint Goal.
-   For the Increment it is the Definition of Done.

These commitments exist to reinforce empiricism and the Scrum values for the Scrum Team and their stakeholders.

### Product Backlog

The Product Backlog is an emergent, ordered list of what is needed to improve the product. It is the single source of work undertaken by the Scrum Team.

Product Backlog items that can be Done by the Scrum Team within one Sprint are deemed ready for selection in a Sprint Planning event. They usually acquire this degree of transparency after refining activities. Product Backlog refinement is the act of breaking down and further defining Product Backlog items into smaller more precise items. This is an ongoing activity to add details, such as a description, order, and size. Attributes often vary with the domain of work.

The Developers who will be doing the work are responsible for the sizing. The Product Owner may influence the Developers by helping them understand and select trade-offs.

#### Commitment: Product Goal

The Product Goal describes a future state of the product which can serve as a target for the Scrum Team to plan against. The Product Goal is in the Product Backlog. The rest of the Product Backlog emerges to define “what” will fulfill the Product Goal.

*A product is a vehicle to deliver value. It has a clear boundary, known stakeholders, well-defined users or customers. A product could be a service, a physical product, or something more abstract.*

The Product Goal is the long-term objective for the Scrum Team. They must fulfill (or abandon) one objective before taking on the next.

### Sprint Backlog

The Sprint Backlog is composed of the Sprint Goal (why), the set of Product Backlog items selected for the Sprint (what), as well as an actionable plan for delivering the Increment (how).

The Sprint Backlog is a plan by and for the Developers. It is a highly visible, real-time picture of the work that the Developers plan to accomplish during the Sprint in order to achieve the Sprint Goal. Consequently, the Sprint Backlog is updated throughout the Sprint as more is learned. It should have enough detail that they can inspect their progress in the Daily Scrum.

#### Commitment: Sprint Goal

The Sprint Goal is the single objective for the Sprint. Although the Sprint Goal is a commitment by the Developers, it provides flexibility in terms of the exact work needed to achieve it. The Sprint Goal also creates coherence and focus, encouraging the Scrum Team to work together rather than on separate initiatives.

The Sprint Goal is created during the Sprint Planning event and then added to the Sprint Backlog. As the Developers work during the Sprint, they keep the Sprint Goal in mind. If the work turns out to be different than they expected, they collaborate with the Product Owner to negotiate the scope of the Sprint Backlog within the Sprint without affecting the Sprint Goal.

### Increment

An Increment is a concrete stepping stone toward the Product Goal. Each Increment is additive to all prior Increments and thoroughly verified, ensuring that all Increments work together. In order to provide value, the Increment must be usable.

Multiple Increments may be created within a Sprint. The sum of the Increments is presented at the Sprint Review thus supporting empiricism. However, an Increment may be delivered to stakeholders prior to the end of the Sprint. The Sprint Review should never be considered a gate to releasing value.

Work cannot be considered part of an Increment unless it meets the Definition of Done.

#### Commitment: Definition of Done

The Definition of Done is a formal description of the state of the Increment when it meets the quality measures required for the product.

The moment a Product Backlog item meets the Definition of Done, an Increment is born.

The Definition of Done creates transparency by providing everyone a shared understanding of what work was completed as part of the Increment. If a Product Backlog item does not meet the Definition of Done, it cannot be released or even presented at the Sprint Review. Instead, it returns to the Product Backlog for future consideration.

If the Definition of Done for an increment is part of the standards of the organization, all Scrum Teams must follow it as a minimum. If it is not an organizational standard, the Scrum Team must create a Definition of Done appropriate for the product.

The Developers are required to conform to the Definition of Done. If there are multiple Scrum Teams working together on a product, they must mutually define and comply with the same Definition of Done.

## End Note

Scrum is free and offered in this Guide. The Scrum framework, as outlined herein, is immutable. While implementing only parts of Scrum is possible, the result is not Scrum. Scrum exists only in its entirety and functions well as a container for other techniques, methodologies, and practices.

### Acknowledgements

#### People

Of the thousands of people who have contributed to Scrum, we should single out those who were instrumental at the start: Jeff Sutherland worked with Jeff McKenna and John Scumniotales, and Ken Schwaber worked with Mike Smith and Chris Martin, and all of them worked together. Many others contributed in the ensuing years and without their help Scrum would not be refined as it is today.

#### Scrum Guide History

Ken Schwaber and Jeff Sutherland first co-presented Scrum at the OOPSLA Conference in 1995. It essentially documented the learning that Ken and Jeff gained over the previous few years and made public the first formal definition of Scrum.

The Scrum Guide documents Scrum as developed, evolved, and sustained for 30-plus years by Jeff Sutherland and Ken Schwaber. Other sources provide patterns, processes, and insights that complement the Scrum framework. These may increase productivity, value, creativity, and satisfaction with the results.

The complete history of Scrum is described elsewhere. To honor the first places where it was tried and proven, we recognize Individual Inc., Newspage, Fidelity Investments, and IDX (now GE Medical).

© 2020 Ken Schwaber and Jeff Sutherland

This publication is offered for license under the Attribution Share-Alike license of Creative Commons, accessible at https://creativecommons.org/licenses/by-sa/4.0/legalcode and also described in summary form at https://creativecommons.org/licenses/by-sa/4.0/. By utilizing this Scrum Guide, you acknowledge and agree that you have read and agree to be bound by the terms of the Attribution Share-Alike license of Creative Commons.
---------------

# Team Matrix 

## Overall Accountability

| Role            | Overall Accountability                                                                                                      |
|-----------------|------------------------------------------------------------------------------------------------------------------------------|
| Product Owner   | Accountable for defining and prioritizing the product backlog, ensuring alignment with business goals and delivering maximum value to stakeholders.             |
| Scrum Master    | Accountable for facilitating the Scrum process, fostering collaboration, and removing impediments. Focus on enabling the team to achieve its highest potential.                   |
| Development Team | Accountable for delivering high-quality increments of work during each sprint. Collaborates to meet sprint goals and continuously improves the product.                             |
| Project Leader   | Accountable for the overall success of the project. Provides leadership, aligns team efforts with organizational objectives, and ensures effective communication with stakeholders. |


## Roles and Responsibility


| Activity              | Product Owner                                               | Scrum Master                                              | Development Team                                    | Project Leader                                               |
|------------------------|------------------------------------------------------------|------------------------------------------------------------|------------------------------------------------------|--------------------------------------------------------------|
| Backlog Prioritization | **A (Accountable):** Prioritizes backlog based on value.    | I (Informed): Kept informed about prioritization decisions. | C (Consulted): May provide input on priorities.       | R (Responsible): Ensures alignment with broader project goals. |
| Sprint Planning        | **A (Accountable):** Defines sprint goals and priorities.   | C (Consulted): Provides input during planning sessions.     | R (Responsible): Commits to completing required tasks.| I (Informed): Kept informed about sprint planning details.     |
| Daily Stand-ups        | I (Informed): Kept informed about daily progress.           | **A (Accountable):** Facilitates and ensures daily updates.  | R (Responsible): Inspect and adapat to any encounters that preventing team to achieve sprint goal | C (Consulted): May provide insights or assistance when needed. |
| Sprint Review          | **A (Accountable):** Presents deliverables to stakeholders. | C (Consulted): Participates in review and provides feedback. | I (Informed): Kept informed about review outcomes.     | R (Responsible): Oversees project alignment and success.        |
| Stakeholder Liaison    | R (Responsible): Ensures positive relationships with stakeholders. | I (Informed): Kept informed about stakeholder interactions.  | C (Consulted): May provide insights or feedback.       | **A (Accountable):** Manages communication with stakeholders.|
| Progress Reporting     | C (Consulted): May provide input on project progress.        | **A (Accountable):** Facilitates reporting and metrics.     | R (Responsible): Provides updates on individual tasks. | I (Informed): Kept informed about overall project progress.      |
| Overarching Project Success      | R (Responsible), C (Consulted): Contributes to overall project success and may provide insights on overall project success.| I (Informed): Kept informed about project success metrics.  | R (Responsible), C (Consulted): Contributes to overall project success and may provide insights on overall project success.| **A (Accountable):** Ensures project success and alignment.     |

## Q&A

**Q1: Why is the Product Owner accountable for backlog prioritization in Scrum?**
- The Product Owner is accountable for defining and prioritizing the product backlog, aligning with business goals and maximizing value for stakeholders, a key principle in Scrum.

**Q2: What is the overall accountability of the Scrum Master?**
- The Scrum Master is accountable for facilitating the Scrum process, fostering collaboration, and removing impediments. Their focus is on enabling the team to achieve its highest potential.

**Q3: What is the primary accountability of the Development Team in Scrum?**
- The Development Team is accountable for delivering high-quality increments of work during each sprint. They collaborate to meet sprint goals and continuously improve the product.

**Q4: Why is a Project Leader included, and what is their overall accountability?**
- A Project Leader is included to provide overall leadership and coordination. Their overall accountability is for the success of the project, providing leadership, aligning team efforts with organizational objectives, and ensuring effective communication with stakeholders.

**Q5: How should a Project Leader align with Scrum principles?**
- A Project Leader should align by supporting the team rather than directing it, ensuring their involvement does not interfere with the self-organizing nature of the Development Team, and promoting transparency, inspection, and adaptation.

**Q6: What is the importance of continuous improvement in Scrum?**
- A6: Continuous improvement is crucial in Scrum to adapt to changing circumstances, enhance collaboration, and optimize processes. It aligns with the Scrum principle of inspecting and adapting.

**Q7: Can the RACI matrix be adjusted based on team dynamics?**
- Yes, the RACI matrix can and should be adjusted based on team dynamics, organizational structure, and project requirements. It's a flexible tool that should evolve to meet the team's needs.

**Q8: What are some essential skills for a Project Leader in a Scrum environment?**
- Essential skills for a Project Leader include leadership, strategic thinking, decision-making, adaptability, communication, organizational skills, conflict resolution, technical knowledge, collaboration, stakeholder management, and a results-oriented mindset.

**Q9: How should a Project Leader contribute to a positive team environment in Scrum?**
- A Project Leader should contribute by fostering a collaborative and inclusive team culture, promoting teamwork and knowledge sharing, and addressing conflicts positively. They should also support the team's self-organization and focus on achieving project goals.

**Q10: What is the significance of transparency, inspection, and adaptation in Scrum?**
- Transparency, inspection, and adaptation are fundamental in Scrum. They support open communication, continuous evaluation of processes, and the ability to make adjustments, aligning with the empirical nature of Scrum.