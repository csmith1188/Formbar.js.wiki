# Formbar.js
> Formbar is a classroom management tool that allows students rich and automated interaction. The core of the Formbar is access to a LED light bar or online virtual bar where information about the class can be displayed. This is normally the answer to a teacher prompt, such as a text response to a question, or a survey like poll with a multitude of possible responses. There's also a multitude of classroom management features to make teaching as fun and easy as possible.

## Features

**Login and Logout:**
When logging in to the Formbar, the user will be sent to a screen with three different options. Log In, New Account, and Use as Guest.

- Log In

This option shows two boxes to input your username and password to log into the Formbar. 

- New Account

Like the Log In page, the New Account page has two text boxes where you can input your username and password. After you have chosen them, you can click "Create Account" and be registered onto the Formbar. 

### Students 

Students have access to a page called the Student Panel (/student). This has a multitude of features which can be accessed.

- **Quiz Mode**

This mode allows for students to take a quiz created by the teacher.

**Taking the Quiz**

When the Student Panel is in Quiz Mode you will be a met with a list of all the questions, in this list you can select a number of answers corresponding to each question. 

Once you take the quiz you will see your score upon hitting the submit button. 

**Other Quiz Features**

Using the query parameter on */student*, *?question=random*, you will receive a random question from the quiz.

You can also enter the index of a question using *?question=(index of question)* this will return the question of the index you entered. (Ex: *?question=0* will return the first question of the quiz)

- **Poll Mode**

Polls are used to take responses from students and use different letters to allocate said responses. Polls can also take a text based response alongside a letter. This allows not only from student teacher interaction, it allows allows students to be fully anonymous to their classmates when saying their response. It also can take up to 26 different letters as a response which is initialized by the teacher.

- **Lesson Mode**

In this mode students can view a lesson created by the teacher. This can include any information about the day's class and you can even view all the previous lessons in the class, just in case you missed a day. These lessons are all stored in a database and are linked to the class.

- Virtual Bar (/virtualbar)

The virtual bar allows for the use of the formbar without the LEDs, and allows teacher to easily access the formbar lessons while being up to terms with the students. This allows for better communication, as well as control from the teachers end, seeing which students co-operate, and who doesn't.

***

### Teachers

- Control Panel (/controlpanel)

The control panel is used as a way to start polls and manage student permissions. As time goes on teachers will gain more features to improve their and the student's classroom experience.  

Each class has a class code which is a four digit key provided at the top of the control panel page. This is used for students who are to join the class on the /selectclass page.

**Starting a Poll**

When you start a poll you are able to select the number of responses it will take, if it will take a text response alongside these, and the prompt which will inform students of the question at hand.

By hitting the labeled "Change Question Names" button you will be prompted with a text box for each response you want. Leaving these blank will result in them being generic letters, but you can use this to have far more insightful responses to a problem. 

**Help Tickets**

When a student submits a help ticket it will appear next to their name, this shows the time it was sent, and the reason, as well as an option to delete the ticket.

**Starting A Lesson**

Under the Start A Lesson tab of the control panel you'll be able to submit your excel spreadsheet. This should use the provided template as a base.

**Student Panel Modes** 

These modes correspond with each major activity in the Student Panel. You can view what each mode does in the Student section of this wiki. 

**Filters and Sorts**

The check boxes present throughout the control panel are a series of filters and sorts. These can be used to filter through and or sort students via specific parameters which you can see next to the check box. 

### Class Setup

**New Class Creation**

- /createclass

Creating a class involves the use of our database to store class data and create a class object. We use this class object to store the data of each classroom as it's own entity. This will allow the formbar website to be used in multiple classrooms around the globe. 

**Joining a Class**
- /selectclass

 Every class has a code which can be shared by the teacher (accessed via the control panel) all a student needs is that code to enter a class.
