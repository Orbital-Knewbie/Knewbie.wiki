### Table of Contents
[1. Introduction](#intro)  
[2. Quick Start](#quickstart)<br>
[3. Features](#features)<br>
&nbsp; &nbsp; [3.1. Reset Password](#pw)<br>
&nbsp; &nbsp; [3.2. Progress Report](#id)<br>
&nbsp; &nbsp; [3.3. Classes](#class)<br>
&nbsp; &nbsp; &nbsp; &nbsp; [3.3.1. Joining A Class](#view)<br>
&nbsp; &nbsp; &nbsp; &nbsp; [3.3.2. Leaderboard](#score)<br>
&nbsp; &nbsp; &nbsp; &nbsp; [3.3.3. Forum](#forum)<br>
&nbsp; &nbsp; [3.4. Quizzes](#quiz)<br>
&nbsp; &nbsp; [3.5. Profile Customization](#customize)<br>
&nbsp; &nbsp; &nbsp; &nbsp; [3.5.1. Profile Settings](#profile)<br>
&nbsp; &nbsp; &nbsp; &nbsp; [3.5.2. Account Settings](#account)<br>
[4. Frequently Asked Questions (FAQ)](#faq)

## <a name="intro">1. Introduction</a><br>
Knewbie is an educational platform that provides tailored content to suit the individual's learning ability. Students will be recommended content based on their current abilities to ensure that they progress at a steady rate. Hence, this will provide motivation for students where they will be able to celebrate their small successes before gradually, attempting tougher challenges. Read on to find out how to use Knewbie.

## <a name="quickstart">2. Quick Start</a><br>
1. Access the Knewbie [website](https://flask-knewbie.herokuapp.com/).

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Homepage.png" alt="Knewbie Homepage">
</p>

2. Click on register to create a new account (make sure you are creating a student account). As you will need an active email account, please ensure you have an email account before continuing.

3. Enter your **FIRST NAME, LAST NAME**, email, password and click on register. By clicking on register, you would have agreed to our [terms and conditions]. (Not up yet)

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Register.png" alt="Register Page">
</p>

4. You will receive a verification link sent to the email address you registered the account with.

5. Log in to the email and verify your account.

<p align="center">
  <img src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Confirmation.png" alt="Confirmation Email">
</p>

6. You can now log in using your email and password!

## <a name="features">3. Features</a><br>
### <a name="pw"> &nbsp; &nbsp; 3.1. Reset Password</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; 1. If you have forgotten your password, you can [reset it here](https://flask-knewbie.herokuapp.com/resetpassword).

&nbsp; &nbsp; &nbsp; &nbsp; 2. Input the email address you created your account with.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/ResetPW.png" alt="Reset Password">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 3. A link will be sent your email address. This link will only be valid for 10 minutes.<br> 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If the link expired, you will have to request for a new one.

<p align="center">
  <img 




src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/ResetPWLink.png" alt="Reset Password Email">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 4. Clicking the link will take you to a page to reset your password.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/ChangePW.png" alt="Change Password Page">
</p>

### <a name="id"> &nbsp; &nbsp; 3.2. Progress Report</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; 1. All students are given a unique Knewbie ID which can be used to access their progress report.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/UniqueID.png" alt="Knewbie ID">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 2. To access your progress report without logging in, scroll to the bottom of the homepage.

&nbsp; &nbsp; &nbsp; &nbsp; 3. Enter your Knewbie ID to retrieve your progress report.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/UniqueIDhome.png" alt="Obtain Progress Report">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 4. The Knewbie ID is confidential. Share with only people you trust (i.e your parents).

&nbsp; &nbsp; &nbsp; &nbsp; 5. The progress report shows the following three graphs. <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - <a name="ovprof">Overall progress over time.</a> <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Difficulty progress over time (percentage of the questions answered correctly, depending on difficulty). <br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; - Topical Progress (proficiency based on the respective topics). 

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/ProgressReport.png" alt="Progress Report">
</p>

### <a name="class"> &nbsp; &nbsp; 3.3. Classes</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; 1. You will be able to view all your enrolled classes from your dashboard.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/ViewClass.png" alt="Student Dashboard">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 2. When you first sign up, you will not have any classes.

#### <a name="view"> &nbsp; &nbsp; &nbsp; &nbsp; 3.3.1. Joining A Class</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1. Only educators will be able to create a class.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2. When your educator create a class, they will share a class code with you.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 3. Under the Join A Class Section on your dashboard, enter the unique code.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/JoinClass.png" alt="Student Dashboard">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 4. Every class has a sidebar to access the various features ([forum](#forum), [quizzes](#quiz), [leaderboard](#score)).

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 5. Within the class, you can access quizzes assigned to your class by your educators as well as all of our [existing tailored quizzes.](#quiz)

#### <a name="score"> &nbsp; &nbsp; &nbsp; &nbsp; 3.3.2. Leaderboard</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1. You can view the progress report of your digital classmates.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Leaderboard.png" alt="Leaderboard">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2. You can contact classmates good at particular topics to assist you. 

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 3. The leaderboard is not meant to be competetive but so you know who to approach for help!

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 4. The leaderboard is sorted based on [overall proficiency](#ovprof).

#### <a name="forum"> &nbsp; &nbsp; &nbsp; &nbsp; 3.3.3. Forum</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1. You are free to use the forum to clarify your doubts or reach out to your educator.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2. The main forum page will display the timestamp of the last post the number of posts as well as the title of the threads.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 3. Students will be able to post a new threads and reply to clarify doubts.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 4. To create a new thread, click on 'Create A New Thread' near the top of the page.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Forum.png" alt="Forum">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 5. Input the title of the thread and the message. Click on post.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Thread.png" alt="New Thread">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 6. To view the content of a thread from the forum, click on the thread title.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 7. You can view the message along with all the other replies.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 8. You can post a reply, edit and delete your posts.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Post.png" alt="New Post">
</p>

### <a name="quiz"> &nbsp; &nbsp; 3.4. Quizzes</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; 1. You can view all tailored quizzes from your dashboard.

&nbsp; &nbsp; &nbsp; &nbsp; 2. Quizzes are sorted into topical and practice quizzes. You can attempt these quizzes at your own time.

&nbsp; &nbsp; &nbsp; &nbsp; 3. Topical quizzes are sorted by topics and practice quizzes will display questions from a mixture of topics.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Quiz.png" alt="Quiz Layout">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 4. Questions are tailored to your ability. Attempting more questions improves the accuracy of those recommended.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/QuizQn.png" alt="Example of A Question">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; 5. The quizzes on your dashboard exclude any quizzes assigned by your educators which can be accessed within the class.

&nbsp; &nbsp; &nbsp; &nbsp; 6. At the end of the quiz, you will get feedback, displaying the questions you get right and wrong.

&nbsp; &nbsp; &nbsp; &nbsp; 7. The correct answers will not be displayed so that you can learn and re-attempt.

&nbsp; &nbsp; &nbsp; &nbsp; 8. You can access your progress report through your dashboard or [homepage](#id).

### <a name="customize"> &nbsp; &nbsp; 3.5. Profile Customization</a><br>
#### <a name="profile"> &nbsp; &nbsp; &nbsp; &nbsp; 3.5.1. Profile Settings</a><br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1. You can change certain features from your profile. 

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2. You can access the settings page from the navigation menu.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 3. In the default settings page, you can change your first name, last name, and profile picture (avatar). Click 'SAVE'.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 4. You can request for a new Knewbie ID if it has been compromised.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Settings_Default.png" alt="Profile Section, Settings">
</p>

#### <a name="account"> &nbsp; &nbsp; &nbsp; &nbsp; 3.5.2. Account Settings</a><br>
<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Settings_Account.png" alt="Account Section, Settings">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1. In the account tab, you can change your password or email associated with your Knewbie Account.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2. You can also deactivate your account. This action is irrevocable.

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 3. Clicking on it will bring you to a page where you would need to input your email to confirm deactivation of your account.

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Deactivate.png" alt="Decativate Account">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 4. A link will be sent to the email you entered. The link will last for 10 minutes.

<p align="center">
  <img src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Deactivate_Email.png" alt="Decativate Account Email">
</p>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 5. Your account will officially be deactivated upon clicking on the link.

## <a name="faq">4. Frequently Asked Questions (FAQ)</a><br>
1. You can access the list of FAQ through the link at the footer (bottom of every page), the navigation bar, or through this [link](https://flask-knewbie.herokuapp.com/faq).

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/FAQ.png" alt="FAQ Page">
</p>

2. If you have a question, issue or feedback not listed here, please do not hesitate to contact us. Similarly to the FAQ page, you can access the contact us page either through the link at the footer, the navigation bar, or through this [link](https://flask-knewbie.herokuapp.com/contact).

<p align="center">
  <img width="460" height="300" src="https://github.com/Orbital-Knewbie/Knewbie/blob/master/docs/images/Contact.png" alt="Contact Page">
</p>