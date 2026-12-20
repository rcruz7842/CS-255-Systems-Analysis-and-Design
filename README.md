# CS 255 - Systems Analysis and Design

## Project Overview
For this course, I worked on analyzing and designing a system for DriverPass. This repository includes my Business Requirements Document from Project One and my System Design Document from Project Two.

## Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?
DriverPass was a company looking to help students better prepare for their DMV driving exams. They wanted a web-based system where customers could access course materials, take practice tests, schedule driving lessons, and keep track of their progress. The system also needed to make it easier for employees to manage reservations, customer information, and instructor and vehicle availability.

### What did you do particularly well?
I'm pretty happy with how my UML diagrams turned out. I spent quite a bit of time working in Lucidchart and rearranging things so the diagrams wouldn't look too cluttered. For my use case diagram, I color-coded the association lines and included a legend to make it easier to follow which functions each user had access to. I wanted the diagrams to be understandable to someone who might not have a technical background.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?
I would probably revisit the layout of my UML class diagram. With so many classes and relationships, it was difficult to organize everything without having lines cross over each other. Some of the details were also difficult to read once I placed the diagrams into my Word document. I'd spend more time experimenting with different layouts and include higher-resolution versions of the diagrams for easier viewing.

### How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?
I referred back to the client interview quite a bit while working on both projects. For example, DriverPass needed to prevent scheduling conflicts, so I included steps in my activity and sequence diagrams to check instructor and vehicle availability before confirming a reservation. I also had to consider what information each employee needed access to based on their job responsibilities. A system could work perfectly from a technical standpoint but still make someone's job more difficult if their needs weren't considered during the design process.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?
Before this course, I was more accustomed to working directly with code rather than spending this much time planning out a system. Creating the UML diagrams helped me visualize how different parts of a program would work together before writing any code. For future projects, I'd like to continue using activity and class diagrams, especially when working on larger programs. I'd also want to review the design with the client before moving too far into development to avoid having to make major changes later.
