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

### Databases

**CS 340 Animal Rescue Dashboard:** A Python dashboard connected to MongoDB for filtering and displaying animal records.

[Download the original and enhanced Animal Rescue Dashboard source code (ZIP)](./CS499_Milestone4_Submission.zip)

### Additional Portfolio Materials

[Download my CS 499 Code Review Video (MP4)](https://github.com/snhustu34/snhustu34.github.io/releases/download/code-review/CS-499.SmallerFile.MilestoneOne.1.mp4)

My enhancement narratives and professional self-assessment will be added as I complete them.
