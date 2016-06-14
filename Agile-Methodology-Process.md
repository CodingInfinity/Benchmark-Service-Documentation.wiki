##Meetings with our Client:

* **11 May 2016** <br>
This was our first meeting with the client (Ms. V. Pieterse) regarding the proposed project. We discussed functional requirements and architectural requirements with the client, including the following aspects:
  * Testing from a user's perspective
  * Security of the underlying system
  * Test data upload and generation
  * Past and current academic research related to benchmarking

After our meeting with the client, we also had a meeting with Mr. C. Cleghorn, from the Department of Computer Science, University of Pretoria, to discuss issues related to architecture design and security measures.

* **20 May 2016**
We had a meeting with the client Ms. Pieterse, Dr. Solms, Ms. Omeleze and Ms. Michael from the University of Pretoria we discussed the initial functional and architectural requirements. During the discussion the following was highlighted:
  * An error in the use case diagram for user management was identified
  * Requirements and reasons for choosing the type of database to be used with this project. It was preliminary agreed that a document-oriented database might be more suited as the data doesn't have a high degree of connection and complexity.
  * A message based architecture will be more suited for message exchange between the backend watcher application and backend management system.

* **23 May 2016**
During the meeting with the client today we discussed the following aspects:
  * The possible order in which coding will be taking place of the management modules as well as the system as a whole. Initially the development of the watcher application and the user module for the management service will be taking place in parallel. This is done to provide the team with enough time to master the JavaScript framework to be used, namely ReactJS.
  * The future of the project as an open source project was also discussed. At the next meeting taking place on Monday the 30th of May 2016, discussion regarding the licensing and branding of the project will be discussed.
  * The client also requested that the architecture but especially the functional documentation be expanded upon with regards to the so called "watcher" application.

* **30 May 2016**
During the meeting with the client today we discussed the following aspects:
  * The client suggested that we take security within our backend system out of the scope the project, ie we will not be using a docker container to run the tests within.
  * We spoke about meetings within the holidays, plan was arranged that at least 2 members meet each week with the client.
  * Domain name and Name of project and the creation of the open source repository will be postponed until the later stages of the project.

* **14 June 2016**
During the meeting with the client today we discussed the following aspects:
  * We discussed the Architectural Requirements document, and that we need to get rid of duplication of text. Add deployment diagrams.
  * Discussed the functional requirements, 2 Modules (Management System, Watcher System). Message bus between the two. Watcher nodes shall be autonomous and use a pulling and pushing system. No host security.
  * Watcher nodes are segregated into jobs ie. time, cpu, memory.
  * Benchmark jobs are seperated into jobs as well.
