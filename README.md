# Adam Perronie

## Computer Science ePortfolio

Welcome to my CS 499 capstone portfolio. I am completing my Bachelor of Science in Computer Science at Southern New Hampshire University and expect to graduate in December 2026. My interests include software development, cybersecurity, and databases.

Throughout this course, I will use this portfolio to share my original projects, planned enhancements, and progress.

### Software Design and Engineering

**CS 360 Weight Tracker:** An Android application for recording and managing weight entries.

[Download the original and enhanced Weight Tracker source code (ZIP)](./CS499_Milestone_Two_Code.zip)

#### Artifact and purpose 

I selected the Weight Tracker Android app from my 2026 CS 360 Mobile Architecture and 
Programming coursework. It uses Java and SQLite to manage weight entries and includes login 
and SMS permission screens. I enhanced it in November 2026 for the software design and 
engineering category. As someone who runs and lifts regularly, I chose an app with a purpose I 
can relate to while improving how it handles accounts and personal records. 
#### Improvements and skills 

The original login screen kept account credentials in memory, and weight entries had no 
account owner. I separated account logic into AccountService, database operations into 
UserRepository and WeightRepository, and password hashing into PasswordHasher. 
SessionManager tracks the signed-in user, while the activities handle screen interactions. This 
shows my ability to organize Java classes around clear responsibilities. 
Accounts now persist in SQLite, and new passwords are stored as salted PBKDF2 hashes. 
Weight records include a user ID, and updates and deletes match both the entry ID and user ID. 
I added date and weight validation and moved account and database work to background 
threads. These changes required more classes, but made the responsibilities easier to follow 
and review. 
#### Course outcomes and plan updates 

This enhancement supports the Outcomes 3, 4, and 5 I identified in Module One. For Outcome 
3, I evaluated the tradeoff between additional classes and maintainability. For Outcome 4, I 
used Java, SQLite, Android Studio, and emulator testing to connect and verify the components. 
For Outcome 5, I addressed account persistence, password storage, input validation, and access 
to personal records. 
My outcome coverage remains the same. One implementation decision was to create 
WeightTrackerSecure.db separately from the original database. Original accounts and records 
are not imported. This avoids assigning old records without known owners, but a migration 
process would be needed to bring that data into the enhanced app. 
#### Learning and testing 

I learned that improving the design means checking how the screens, services, and repositories 
work together. Keeping the database column names and method calls consistent was an 
important part of connecting the changes. Password hashing also needed to run away from the 
screen thread so login could remain responsive. 
In the emulator, I tested registration, login, adding and updating entries, and saving data after 
stopping and restarting the app. A second account did not display the first account’s entry. 
Invalid dates, zero weight, duplicate usernames, and incorrect passwords were rejected. I also 
confirmed that deleting one of two entries left the other in place. These checks helped me 
verify the main features, although they do not replace a complete automated test suite.

### Algorithms and Data Structures

**CS 300 Course Planner:** A C++ program that uses a binary search tree to organize and search course information.

[Download the original and enhanced Course Planner source code (ZIP)](./CS499_Milestone_Three_Code.zip)

I originally built this C++ course planner for Project Two in CS 300. It loads courses from a CSV file, prints them in order, and lets you look up a course and see its prerequisites. I picked it for my ePortfolio because I already knew how to build a binary search tree, and I wanted to see how I could make it handle courses that were already sorted when the program loaded them.
For this enhancement, I changed the original tree into an AVL tree. I added a height to each node and used left and right rotations to rebalance the tree when one side got too tall. The hardest part for me was following where each branch goes during a rotation. I learned that I have to update the height of the node that moves down first because the node that moves up uses that height in its own calculation.
I tested the program in Visual Studio with the original CSV first. It printed all eight courses in order, and when I looked up CSCI400, it showed CSCI301 and CSCI350 as prerequisites. Then I put the same eight courses in a new CSV in sorted order and loaded it. My enhanced tree had a height of 4, and all eight courses still printed in order. With the original insertion logic, those same eight courses in sorted order would form a chain with a height of 8. That helped me see how the order of the input affects how many nodes a search may have to go through.
This enhancement supports Outcomes 3 and 4 from my Module One plan. For Outcome 3, I used a different tree design to improve worst-case search performance from O(n) to O(log n). The tradeoff is that each node stores a height and insertion has to check whether the tree needs a rotation. For Outcome 4, I implemented the change in C++ and tested it in Visual Studio with both CSV files. I’m keeping the same two outcomes I planned in Module One.


### Databases

**CS 340 Animal Rescue Dashboard:** A Python dashboard connected to MongoDB for filtering and displaying animal records.

[Download the original and enhanced Animal Rescue Dashboard source code (ZIP)](./CS499_Milestone4_Submission.zip)

For my database enhancement, I chose the Animal Rescue Dashboard I built in CS 340 
Client/Server Development in spring 2026. I used Python, Dash, and MongoDB to build a 
dashboard that helps users narrow down animal shelter records based on the type of rescue 
work they need. The dashboard shows the matching animals in a table, summarizes the most 
common breeds in a chart, and displays the location of the selected animal on a map. 
I chose this dashboard for my ePortfolio because it shows how I can improve the way an 
application gets and uses data. My original dashboard showed 10 animals per page, but it 
loaded every matching record into Python first. I changed it so MongoDB sends only the records 
needed for the current page. I also moved the breed counts into a MongoDB aggregation so the 
chart still covers every animal that matches the rescue filter. To improve how the dashboard 
connects to the database, I removed the hard-coded login credentials and made the connection 
configurable through an environment variable. 
I met the three course outcomes I planned in Module One. For Outcome 3, I compared the 
same Water Rescue query before and after adding a compound index. Both runs returned 10 
records, but MongoDB examined 833 documents with the index compared with 10,000 before. 
For Outcome 4, I used Python and MongoDB to implement and test pagination and breed 
aggregation. I checked that moving to Page 2 changed the rows while the chart stayed the 
same, and that selecting Water Rescue took the table back to Page 1. For Outcome 5, I removed 
the hard-coded database credentials and added checks for rescue categories, page numbers, 
and page sizes. These changes covered the outcomes I planned, so I kept my original outcome 
coverage. 
The hardest part was getting the original dashboard to run on my laptop. MongoDB was 
running, but the shelter collection was empty. Once I found the original CSV and imported all 
10,000 records, I could test my changes one at a time. I learned that showing 10 rows per page 
and asking the database for 10 rows are two different things. I also learned that I can use 
MongoDB’s execution statistics to check whether an index actually reduces the amount of work 
a query does.

### Additional Portfolio Materials

[Download my CS 499 Code Review Video (MP4)](https://github.com/snhustu34/snhustu34.github.io/releases/download/code-review/CS-499.SmallerFile.MilestoneOne.1.mp4)

My enhancement narratives and professional self-assessment will be added as I complete them.
