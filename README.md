# Cplusplus-Program
# Grocery Tracker Project Reflection

# Summarize the project and what problem it was solving.  
The Grocery Tracker project is designed to analyze and track the frequency of items purchased at a grocery store. It addresses the problem of organizing and retrieving purchase data efficiently. The program reads item data from a file, allows users to query frequencies of specific items, displays a full frequency list, generates a histogram, and saves the data to a backup file for future use. This solution is practical for inventory management and trend analysis in retail.

# What did you do particularly well?  
I excelled in creating a modular design using the `GroceryTracker` class, ensuring clean separation of responsibilities. The use of `std::map` for frequency storage provided fast and efficient lookups and updates. I also implemented a user-friendly interface with a menu-driven system, making the program easy to navigate.

# Where could you enhance your code?  
There are several areas for improvement:
- **Error Handling**: Enhancing error messages for file operations would improve user feedback.
- **Input Validation**: Validating user inputs for menu choices and item names would prevent crashes and improve program robustness.
- **Scalability**: Integrating a database for data storage instead of text files could handle larger datasets more effectively.  

These improvements would enhance efficiency, security, and overall user experience.

# Which pieces of the code did you find most challenging to write, and how did you overcome this?  
Designing the histogram functionality was particularly challenging, as it required dynamically representing item frequencies with asterisks. I simplified this by iterating through the `map` and leveraging string manipulation to generate the visual representation. To overcome challenges, I used online C++ documentation, forums, and tested different approaches to refine the logic.

# What tools or resources are you adding to your support network?  
I have added resources such as C++ documentation, Stack Overflow, and tutorial sites for reference. Additionally, I am enhancing my knowledge of debugging tools and version control (Git) to improve project management and collaboration.

# What skills from this project will be particularly transferable to other projects or coursework?  
This project strengthened my abilities in object-oriented programming, file handling, and working with data structures like `std::map`. These skills are directly applicable to other projects involving data analysis, system design, or processing user inputs. Moreover, the experience with modular design will help in structuring complex programs effectively.

# How did you make this program maintainable, readable, and adaptable?  
To ensure maintainability, I followed these practices:
- **Readable Code**: I used consistent naming conventions, comments, and a logical structure to make the code easy to understand.
- **Modularity**: Encapsulating functionalities within the `GroceryTracker` class makes the program more organized and easier to extend.
- **Adaptability**: Separating file paths and logic from the main program flow allows for easy updates, such as changing input sources or adding new features.

These steps ensure the program remains clear and functional for future modifications or users.

# README Update  

## Computer Science Program 

### How do I interpret user needs and implement them into a program? How does creating “user stories” help with this?  
Interpreting user needs requires a combination of active listening, research, and iterative feedback. By engaging with stakeholders, gathering requirements, and analyzing workflows, I can translate abstract needs into concrete features. Creating **user stories** helps by breaking down requirements into clear, actionable tasks that focus on the end-user experience. These stories serve as a guide for development, ensuring that each feature aligns with real-world use cases. They also promote prioritization, making it easier to deliver high-value functionality early in the process.  

### How do I approach developing programs? What Agile processes do I hope to incorporate into my future development work?  
My approach to development follows a structured yet adaptable methodology. I begin by gathering requirements, creating user stories, and designing system architecture. I prioritize iterative development and continuous testing to catch issues early. In my future development work, I aim to incorporate Agile practices such as **Scrum** for structured sprints and **Kanban** for workflow visualization. **Test-Driven Development (TDD)** and **Continuous Integration/Continuous Deployment (CI/CD)** will also be key practices to ensure maintainability and reliability.  

### What does it mean to be a good team member in software development?  
Being a good team member means collaborating effectively, communicating openly, and contributing to a positive development culture. It involves writing clean, well-documented code, providing constructive feedback during code reviews, and being receptive to others’ suggestions. Additionally, good team members proactively help resolve blockers, respect deadlines, and adapt to the evolving needs of a project. Ultimately, teamwork in software development is about aligning individual efforts to achieve a shared goal efficiently and effectively.  

# README Update

Computer Science Program

Briefly summarize The Gaming Room client and their software requirements.
The Gaming Room is a company looking to expand their successful Android game, Draw It or Lose It, to additional platforms such as iOS, Windows, and web browsers. They needed a software design that would ensure cross-platform compatibility, scalability, and consistent gameplay across all environments. The solution had to promote reusability, modularity, and long-term maintainability.

What did you do particularly well in developing this documentation?
I clearly structured the design document to be understandable for both technical and non-technical audiences. I focused on outlining system components, identifying major classes and interactions, and providing scalable architecture suggestions. This helped communicate the project vision effectively.

What about the process of working through a design document did you find helpful when developing the code?
Writing the design document first helped me plan the structure and dependencies of the software ahead of time. It forced me to think critically about potential challenges, organize features logically, and focus on user-centered design from the beginning.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?
If I were to revise one part, I would expand on the scalability section. I would provide more technical examples related to load balancing and optimizing database performance to better future-proof the application.

How did you interpret the user’s needs and implement them into your software design? Why is it so important to consider the user’s needs when designing?
I interpreted the user’s needs by focusing on simplicity, responsiveness, and consistent gameplay across different platforms. Considering user needs is crucial because it ensures the software is intuitive, engaging, and meets real-world expectations, which increases user satisfaction and product success.

How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?
I used a modular, scalable, and layered approach, applying design patterns like MVC (Model-View-Controller) to separate concerns. In future projects, I would incorporate more user research early on and continue using strategies like modular design, agile iterations, and frequent testing to create robust, user-centered applications.

# README Update

Project Reflection

Ensuring Code Functionality and Security
To make sure my code and software are functional and secure, I follow a combination of testing and best practices. I write unit tests for each component to verify that the code behaves as expected and performs under different scenarios. I also review the code for common security issues, validate inputs, and follow secure coding standards to prevent vulnerabilities. Code reviews and automated testing pipelines further help catch potential problems before deployment.

Interpreting User Needs
Understanding user needs is critical to building useful software. I achieve this by reviewing requirements documents, asking clarifying questions, and sometimes creating user stories or scenarios. Once I understand what users expect, I incorporate those needs into the program through clear features, intuitive interfaces, and workflows that match real-world usage. This ensures that the software solves actual problems and meets the intended goals.

Approach to Designing Software
When designing software, I follow a structured process that includes analyzing requirements, modeling the system (using UML diagrams, for example), and planning how different components will interact. I consider modularity, scalability, and maintainability to make the system easier to extend or update in the future. Iterative design and prototyping also allow me to adjust the system based on testing results or user feedback, ensuring a practical and reliable final product.

# README Update  

Project Reflection: DriverPass

Project Summary
The DriverPass project was a system design assignment for a client seeking a platform to manage driving lessons and student information. The client wanted a system that would allow students to schedule lessons, instructors to manage availability, and administrators to oversee operations efficiently.

Strengths
I believe I did particularly well in clearly documenting the business requirements and translating them into a structured system design. My UML diagrams and process models effectively illustrated how the system would function and interact with different users.

Areas for Improvement
If I were to revise one part of my work, I would refine the sequence diagrams to include more detailed error-handling and edge cases. This would improve clarity and make the design more robust in anticipating potential issues.

Interpreting User Needs
I interpreted the user’s needs by carefully reviewing the client’s requirements, asking clarifying questions, and creating use cases and workflows that reflected real-world processes. Considering user needs is critical because a system that doesn’t align with how people actually use it can lead to inefficiencies or frustration.

Approach to Designing Software
I approach software design by analyzing requirements, modeling the system with UML diagrams, and planning interactions between components. In future projects, I would continue using techniques like prototyping, iterative design, and stakeholder feedback to ensure the system is practical, scalable, and meets user expectations.

# README Update  

CS340 Portfolio Reflection

Writing Maintainable, Readable, and Adaptable Programs

I write maintainable and adaptable programs by organizing my code into smaller sections, using clear names, and avoiding unnecessary repetition. In this project, I created a CRUD Python module to connect to the MongoDB database. This allowed me to separate database operations from the dashboard code. Instead of writing database queries directly into every dashboard component, I could reuse the same module to create, read, update, and delete records. This made the code easier to understand, test, and maintain. In the future, I could reuse this module in other Python applications that need to interact with MongoDB databases.

Approaching Problems as a Computer Scientist

When approaching a problem as a computer scientist, I start by understanding the client's requirements and breaking the problem into smaller, manageable tasks. For the Grazioso Salvare project, I needed to connect the animal shelter database to a dashboard that would help users identify animals based on specific rescue criteria. I worked through the database connection, CRUD functionality, queries, and dashboard components before testing the application. Compared with some previous assignments, this project required me to bring several concepts together into one working application. In future projects, I would continue to review the client's needs carefully, plan the database structure, develop reusable code, and test each component before putting everything together.

The Importance of Computer Science

Computer scientists solve problems by designing software and systems that help people work more efficiently with information. Their work matters because organizations rely on accurate data and useful applications to make decisions. The dashboard I developed for Grazioso Salvare provides a way to view and filter animal shelter records instead of requiring users to search through database documents manually. This could help the organization identify animals that meet particular rescue requirements and make the information easier to understand. Projects like this demonstrate how software can turn raw data into a practical tool that supports an organization's goals.

## CS 330 Portfolio Reflection

### 1. How do I approach designing software?

My approach to designing software is to start by understanding the requirements and breaking the project into smaller parts. During this project, I improved my ability to plan and organize a 3D scene by deciding which objects, shapes, textures, and lighting would work together. I followed the project milestones to build my scene step by step, starting with basic shapes and gradually adding textures, camera controls, and lighting. This approach helped me avoid becoming overwhelmed and made it easier to identify problems. I can apply the same planning process to future projects by setting smaller goals and making sure each part works before moving on.

### 2. How do I approach developing programs?

Throughout this project, I learned new ways to organize code using classes, functions, and reusable components. I worked with OpenGL, C++, and shaders to create objects and apply textures and lighting. Iteration was an important part of the development process. I frequently tested my changes, identified problems, and made adjustments until the scene looked and worked as expected. My approach to programming has improved because I now understand the importance of building and testing smaller sections rather than trying to complete everything at once. Each milestone helped me build on what I had already completed and gave me more confidence working with unfamiliar code.

### 3. How can computer science help me in reaching my goals?

This project gave me a better understanding of computational graphics, visualization, and how software can be used to create interactive environments. These skills can help me in future educational projects by improving my programming and problem-solving abilities. Professionally, my goal is to move into IT security within my current company. While 3D graphics may not directly relate to every aspect of cybersecurity, the programming experience, attention to detail, troubleshooting, and logical thinking I developed are skills that apply to many areas of computer science. This project also helped me become more comfortable learning new technologies and working through challenging problems.

# CS 370 – Module Eight Journal
## Pirate Intelligent Agent

### Project Overview: What Work Did I Complete?

For this project, I developed an intelligent agent that learned how to navigate a maze and find hidden treasure using reinforcement learning. The starter code provided the maze environment, game experience functionality, neural network structure, and basic agent framework. My primary responsibility was completing the `qtrain()` function in the `TreasureHuntGame.ipynb` notebook.

I implemented the deep Q-learning training process, including exploration and exploitation, experience replay, neural network training, and target network updates. I also worked with the training parameters to improve the agent's performance. My final implementation achieved a 100% win rate at epoch 174, demonstrating that the agent successfully learned how to navigate the maze and reach the treasure.

### What Do Computer Scientists Do and Why Does It Matter?

Computer scientists solve problems by developing software, designing systems, and using technology to make processes more efficient. Their work impacts nearly every industry, including healthcare, education, business, manufacturing, and security. This course demonstrated how artificial intelligence can be used to solve problems by allowing computers to learn from experience rather than relying entirely on programmed instructions.

### How Do I Approach a Problem as a Computer Scientist?

I approach problems by first understanding what needs to be accomplished and breaking the problem into smaller steps. I then identify the tools and resources needed, develop a solution, and test it to determine what works and what needs improvement. This project helped me understand the importance of testing, troubleshooting, and adjusting training parameters to improve results. It also showed me that solving a problem often requires patience and multiple attempts before reaching the desired outcome.

### What Are My Ethical Responsibilities to the End User and the Organization?

Computer scientists have a responsibility to develop software that is reliable, secure, and fair. When working with artificial intelligence, it is especially important to consider the data used to train models and how decisions made by those models could affect people. Developers should protect personal information, minimize bias, test their systems for accuracy, and be transparent about their limitations. They should also make sure that technology is being used responsibly and benefits both the organization and the people using it.
