# CS-360-Module-Eight

***Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?***

The goal of the app was to create a simplified weight tracking application that would allow the end user to record their weight and monitor their progress toward a goal weight. The app was designed to make tracking progress easy by allowing a user to save weight entries, set a goal, and view their weight history in one place.

***What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?***

The app includes login and registration, a dashboard, weight history, adding and managing weight entries, goal weight settings, and SMS notification settings. I then kept the interface simple and organized so the user could quickly understand where to enter information, view their progress, and change their goals without having to navigate through complicated menus.

***How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?***

I tried to approach development by breaking the app into smaller features and working on each one individually before connecting everything together. I also then reused methods where possible and kept database operations organized, which is an approach I can use in future projects to make larger applications easier to develop and troubleshoot.

***How did you test to ensure your code was functional? Why is this process important, and what did it reveal?***

I tested the app frequently using the Android Studio emulator by creating users, logging in, adding and deleting weight entries, changing goals, and checking the SMS notification features. Testing was important because it revealed problems with database updates, displaying saved information, and goal notification logic that were not always obvious while writing the code.

***Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?***

One challenge was getting the goal weight and SMS notification system to work correctly for users who wanted either to lose or gain weight. I had to adjust the logic so the app could determine when a user reached their goal based on their selected direction and only send a notification when the correct conditions were met.

***In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?***

I was successful with connecting the app's user interface to the SQLite database and making the information specific to each logged-in user. This then showed my ability to combine UI design, Java code, database operations, and user input to create a functional mobile application.
