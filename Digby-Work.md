With all work I have undertaken throughout the project I have provided thorough documentation to facilitate use by group members. I performed the role as back-end developer and researcher. My code was written to be easily adaptable as the project was intended to be iterative, and having code that was easily reusable was intended to save time as the prototype evolved. 

## [Research](https://github.com/deco3500-2017/lornasfanbois/wiki/Research)
I conducted research using a combination of academic sources, news paper articles, and interviews/discussions with teachers. I synthesised the data from these sources into documentation that assisted to identify factors that contribute to the issue we are addressing within our domain. Research was written to a high level, and kept relevant to the topic to reduce the need for revision later in the project.
 
I performed interviews and discussions with teachers early in the project as part of research to gather data from people who are the target audience of the final prototype. 

From these sources, I identified prototype requirements and used these as the basis for developing functionality for prototypes (my paper prototype and results of early testing sessions can be found under section one of [this wiki](https://github.com/deco3500-2017/lornasfanbois/wiki/Week-8-Stand-Up-Paper-Prototyping)).

Research was an on-going process throughout the project.

## Paper Prototyping
I created a paper prototype early in the project to allow exploration of requirements that had resulted from project research. The results of this session were analysed, and used to inform development of the early electronic prototype. 

This prototype was tested with a number of surrogate users, and their feedback is recorded on the [Paper Prototyping wiki](https://github.com/deco3500-2017/lornasfanbois/wiki/Week-8-Stand-Up-Paper-Prototyping) under the photos of my paper prototype. This feedback was used to inform development and identify issues with the early concept.

## Electronic Prototype

I began work on the electronic prototype early in an attempt to allow time for testing, revision, and refinement of the prototype. Adaptable back-end functionality that could just be plugged into a front end was written and extensively documented. 

### Database
I created the database early in the project to facilitate generation of prototypes. This was initially a collection of tables created with the intention of eventually being able to support functionality that would be required of the system. Integrity constraints were not introduced into the database early on to enable testing of code without having to account for the additional inconvenience constraints introduced. As functionality in the php was refined, integrity constraints were introduced in line with good practice. The database has been in a continual state of development since its creation, and is being adapted and developed as functionality in the system evolves.

Integrity constraints were introduced to the database following the development and testing of code that interacted with the table. The schema including constraints (represented by the coloured lines) can be viewed below (this is subject to change as the requirements of the prototype develop). I maintained and kept the database updated throughout the project.

![database schema](https://user-images.githubusercontent.com/30386028/31572222-2186f714-b0e4-11e7-9e95-0f2b6708a531.PNG)

### PhP + Backend functionality
I began development of the backend during the research phase. Several key pieces of functionality were identified early on in the process, and generic code was written that could fulfil these requirements. Code was designed with a forward-thinking flexible approach, and thoroughly document to facilitate use by group members. I began by creating component includes of parts of the system, and generic structural code such as the head and closing tags. I then moved on to creating php database functionality. 

These documents were created with a similar approach to the other php documents that users would actually see. So they have been split into different functionality that can be included and called as necessary, and contain generic functions that perform functionality that comprises functionality that is going to be required in order to meet our MVP. 

### Writing and storing posts
Posting was the first part of the system I created. This was the basis of our concept, and was prioritised accordingly.

### Tagging posts
Post tagging was prototyped as a way for users to be able to group their posts. Users are able to associate a number of tags with their posts, and will be able to search other user's posts using these tags.

### Viewing Posts
Functions were written to print out posts for both testing purposes, and so functionality could be demonstrated to test users. This system was further developed to facilitate the inclusion of commenting and liking of posts. 

### Fixing Previously Working Functionality
Had a number of issues with the introduction of bootstrap that broke previously working functionality. Had to diagnose and fix these issues. 

### Commenting 
I wrote the commenting system to allow users to asynchronously comment on posts, and have relevant information within the HTML update to reflect the added comment, as well as have this information stored in the database. This involved creating relevant front-end elements and JavaScript, PhP, and database functionality. This system is part of the MVP and was prioritised accordingly. 

### Liking
I wrote the system for liking posts. This system was created to increase the level of social interaction of the application, and give users an idea of the ways that the quality of content would be controlled by users. This helps demonstrate the potential value of the system.

### Approving Posts
I created a very rough system to allow approval of posts. This system was intended to allow demonstration of the quality control system that will ensure content on the site is professional and appropriate. 

### Styling
I added some basic styling to the site to increase the readability of posts and comments, as well as provide visual indications that elements are interactable.   


