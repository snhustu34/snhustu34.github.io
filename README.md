# Adam Perronie

**Computer Science ePortfolio** · Southern New Hampshire University · CS 499 · December 2026

[Self-assessment](#professional-self-assessment) · [Code review](#code-review) · [Weight Tracker](#weight-tracker) · [Course Planner](#course-planner) · [Animal Rescue Dashboard](#animal-rescue-dashboard)

## Professional Self-Assessment

[Download self-assessment (Word)](./Professional_Self_Assessment.docx)

At work, I record fill heights and quality checks on a bottling line. If I enter a measurement wrong, the next person looking at that record may have no way of knowing it. That’s one reason I’m interested in software development and databases. I want to build tools that help people catch mistakes early and make decisions based on information they can trust.

During my capstone at Southern New Hampshire University, I balanced full-time work with school and raising a family. I learned to break larger assignments into pieces I could finish and test. Coming back to my earlier projects in CS 499 gave me a chance to see how well I had explained my decisions. I found out pretty quickly which parts I could follow and which ones I needed to trace through the code again.

### Working with a team

In the Marine Corps, I supervised groups of Marines. One thing I took from that experience is that giving directions and making sure everybody understands the plan are two different things. I carry that into a code review by explaining what the user needs, walking through the current behavior, and identifying the decision I need help with.

In the DriverPass project, I used UML diagrams to turn a client’s requirements into a design. For a customer, I’d walk through what happens when someone schedules a driving lesson. For a developer, I’d ask where the system checks availability and what happens if two people request the same time. Walking through that example together gives both people a chance to catch a missing requirement before anyone writes code.

### How I evaluate my work

In my Corner Grocer project, I had to turn a list of purchases into item counts. Counting each item as I read the file meant I could reuse those counts for individual searches and a histogram. That took extra memory, but it saved me from reading the entire file every time someone wanted a count. I’ve learned to start with what the user will do most often when I choose a data structure.

Writing JUnit tests for my Java contact, task, and appointment services helped me turn requirements into checks I could repeat. In my Travlr full-stack project, I followed requests from the admin interface through the API to MongoDB and used Postman to check responses. Working with JSON Web Tokens made me think about where access should be enforced. Hiding an edit button still leaves the server responsible for checking who can change a record.

### What these three projects show

I run and lift regularly, so the Weight Tracker was an easy choice for me. I wanted to know whether an entry would still be there after restarting the app and whether someone else using the same device could see it. Testing with two accounts gave me a practical way to check both questions.

My Course Planner and Animal Rescue Dashboard taught me how much work can happen behind a simple screen. With eight sorted courses, my balanced tree had a height of four instead of the eight levels the original insertion order would produce. On the dashboard, the Water Rescue query returned ten results both before and after indexing, but MongoDB examined 833 documents instead of 10,000. Those are measurements I can explain to someone deciding whether a change is worth maintaining.

Looking back at the five program outcomes, I see my strongest evidence for collaboration and communication in the code review and the revisions that followed. I walked through the source code on screen so another developer could follow my decisions. When Professor Sanford asked for more than the eight-course example, I added a comparison table that an advisor can read without knowing C++. That same comparison shows how I evaluated a design tradeoff. The database results show how I used development tools to check a change, and the two-account test shows how I checked privacy from a user’s perspective.

Together, these projects show how I approach a problem from the person entering a record to the code that finds it and the database that returns it. My goal is to work on software that supports day-to-day operations. I’d like to bring what I know from the production floor into conversations with the people designing those systems, especially when deciding who can change a record and how the next shift will know it’s accurate.

[Back to top](#adam-perronie)

## Code Review

In this walkthrough, I show how each original project works, explain the problems I found, and describe the changes I planned. The three projects below show what I implemented and how I tested it.

[Download my CS 499 Code Review Video (MP4)](https://github.com/snhustu34/snhustu34.github.io/releases/download/code-review/CS-499.SmallerFile.MilestoneOne.1.mp4)

## Weight Tracker

**CS 360 · Software Design and Engineering · Java and SQLite**

[Original and enhanced code (ZIP)](./CS499_Milestone_Two_Code.zip) · [Download narrative (Word)](./Milestone_Two_Narrative.docx)

### Artifact and purpose

I selected the Weight Tracker Android app from my 2026 CS 360 Mobile Architecture and Programming coursework. It uses Java and SQLite to manage weight entries and includes login and SMS permission screens. I enhanced it in November 2026 for the software design and engineering category. As someone who runs and lifts regularly, I chose an app with a purpose I can relate to while improving how it handles accounts and personal records.

### Improvements and skills

The original login screen kept account credentials in memory, and weight entries had no account owner. I separated account logic into AccountService, database operations into UserRepository and WeightRepository, and password hashing into PasswordHasher. SessionManager tracks the signed-in user, while the activities handle screen interactions. This shows my ability to organize Java classes around clear responsibilities.

Accounts now persist in SQLite, and new passwords are stored as salted PBKDF2 hashes. Weight records include a user ID, and updates and deletes match both the entry ID and user ID. I added date and weight validation and moved account and database work to background threads. These changes required more classes, but made the responsibilities easier to follow and review.

### Course outcomes and plan updates

This enhancement supports Outcomes 3, 4, and 5 I identified in Module One. For Outcome 3, I evaluated the tradeoff between additional classes and maintainability. For Outcome 4, I used Java, SQLite, Android Studio, and emulator testing to connect and verify the components. For Outcome 5, I addressed account persistence, password storage, input validation, and access to personal records.

My outcome coverage remains the same. One implementation decision was to create WeightTrackerSecure.db separately from the original database. Original accounts and records are not imported. This avoids assigning old records without known owners, but a migration process would be needed to bring that data into the enhanced app.

### Learning and testing

I learned that improving the design means checking how the screens, services, and repositories work together. Keeping the database column names and method calls consistent was an important part of connecting the changes. Password hashing also needed to run away from the screen thread so login could remain responsive.

In the emulator, I tested registration, login, adding and updating entries, and saving data after stopping and restarting the app. A second account did not display the first account’s entry. Invalid dates, zero weight, duplicate usernames, and incorrect passwords were rejected. I also confirmed that deleting one of two entries left the other in place. These checks helped me verify the main features, although they do not replace a complete automated test suite.

After Professor Sanford recommended more automated testing, I went back to the checks I ran in the emulator. The first test I’d automate would sign in as a second user and try to update and delete the first user’s entry by its ID. I’d check that both operations affect zero rows and that the original entry is still there. I’d also repeat the incorrect-password check and reopen the database after a valid update to verify that the change was saved. These are my next steps for automated testing. My results above come from manual testing.

[Back to top](#adam-perronie)

## Course Planner

**CS 300 · Algorithms and Data Structures · C++**

[Original and enhanced code (ZIP)](./CS499_Milestone_Three_Code.zip) · [Download narrative (Word)](./Milestone_Three_Narrative.docx)

I originally built this C++ course planner for Project Two in CS 300. It loads courses from a CSV file, prints them in order, and lets you look up a course and see its prerequisites. I picked it for my ePortfolio because I already knew how to build a binary search tree, and I wanted to see how I could make it handle courses that were already sorted when the program loaded them.

For this enhancement, I changed the original tree into an AVL tree. I added a height to each node and used left and right rotations to rebalance the tree when one side got too tall. The hardest part for me was following where each branch goes during a rotation. I learned that I have to update the height of the node that moves down first because the node that moves up uses that height in its own calculation.

I tested the program in Visual Studio with the original CSV first. It printed all eight courses in order, and when I looked up CSCI400, it showed CSCI301 and CSCI350 as prerequisites. Then I put the same eight courses in a new CSV in sorted order and loaded it. My enhanced tree had a height of 4, and all eight courses still printed in order. With the original insertion logic, those same eight courses in sorted order would form a chain with a height of 8. That helped me see how the order of the input affects how many nodes a search may have to go through.

### Expanded testing

Professor Sanford pointed out that eight courses only showed part of the picture. For the final portfolio, I expanded the comparison to include 100, 1,000, and 5,000 generated course IDs. The same IDs went into both versions in ascending, descending, and shuffled order. The checks looked up every inserted ID and verified the height and balance at each AVL node. The table shows tree height in levels. The Course Planner ZIP also includes CompareTrees.cpp, Results.csv, and instructions for repeating the tests so others can verify my results.

**Tree height in levels** · Each pair shows original tree height / AVL tree height.

| Course IDs | Ascending | Descending | Shuffled |
| ---: | ---: | ---: | ---: |
| 100 | 100 / 7 | 100 / 7 | 14 / 8 |
| 1,000 | 1,000 / 10 | 1,000 / 10 | 25 / 12 |
| 5,000 | 5,000 / 13 | 5,000 / 13 | 26 / 15 |

All four rotation cases passed. Inserting 3, 2, 1 tested left-left, and 1, 2, 3 tested right-right. The two double rotations used 3, 1, 2 for left-right and 1, 3, 2 for right-left. Each tree ended with 2 at the root and a height of two. What stood out to me was how much input order mattered. With 5,000 shuffled IDs, the original tree was 26 levels tall. Sorting those same IDs pushed it to 5,000 levels. The AVL tree stayed at 15 levels or fewer in both runs. These numbers measure tree height, not elapsed time.

### Course outcomes

This enhancement supports Outcomes 3 and 4 from my Module One plan. For Outcome 3, I used a different tree design to improve worst-case search performance from O(n) to O(log n). The tradeoff is that each node stores a height and insertion has to check whether the tree needs a rotation. For Outcome 4, I implemented the change in C++ and tested it in Visual Studio with both CSV files. I’m keeping the same two outcomes I planned in Module One.

[Back to top](#adam-perronie)

## Animal Rescue Dashboard

**CS 340 · Databases · Python, Dash and MongoDB**

[Original and enhanced code (ZIP)](./CS499_Milestone4_Submission.zip) · [Download narrative (Word)](./Milestone_Four_Narrative.docx)

For my database enhancement, I chose the Animal Rescue Dashboard I built in CS 340 Client/Server Development in spring 2026. I used Python, Dash, and MongoDB to build a dashboard that helps users narrow down animal shelter records based on the type of rescue work they need. The dashboard shows the matching animals in a table, summarizes the most common breeds in a chart, and displays the location of the selected animal on a map.

I chose this dashboard for my ePortfolio because it shows how I can improve the way an application gets and uses data. My original dashboard showed 10 animals per page, but it loaded every matching record into Python first. I changed it so MongoDB sends only the records needed for the current page. I also moved the breed counts into a MongoDB aggregation so the chart still covers every animal that matches the rescue filter. To improve how the dashboard connects to the database, I removed the hard-coded login credentials and made the connection configurable through an environment variable.

### Results and course outcomes

I met the three course outcomes I planned in Module One. For Outcome 3, I compared the same Water Rescue query before and after adding a compound index. Both runs returned 10 records, but MongoDB examined 833 documents with the index compared with 10,000 before.

For Outcome 4, I used Python and MongoDB to implement and test pagination and breed aggregation. I checked that moving to Page 2 changed the rows while the chart stayed the same, and that selecting Water Rescue took the table back to Page 1. For Outcome 5, I removed the hard-coded database credentials and added checks for rescue categories, page numbers, and page sizes. These changes covered the outcomes I planned, so I kept my original outcome coverage.

### What I learned

The hardest part was getting the original dashboard to run on my laptop. MongoDB was running, but the shelter collection was empty. Once I found the original CSV and imported all 10,000 records, I could test my changes one at a time. I learned that showing 10 rows per page and asking the database for 10 rows are two different things. I also learned that I can use MongoDB’s execution statistics to check whether an index actually reduces the amount of work a query does.

Professor Sanford highlighted how the breed chart stayed accurate as the table changed pages. That helped me explain why I separated the table query from the breed aggregation. A rescue team looking at the second page still needs a summary of all matching animals. Counting only the ten visible rows could change which breed looks most common every time someone clicks Next. The index also has a cost in storage and extra work when records change. I’d check the other rescue filters before deciding whether another index is worth adding.

[Back to top](#adam-perronie)

