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

- Polls (/poll)

Polls are used to take responses from students and use different letters to allocate said responses. Polls can also take a text based response alongside a letter. This allows not only from student teacher interaction, it allows allows students to be fully anonymous to their classmates when saying their response. It also can take up to 26 different letters as a response which is initialized by the teacher.

- Chat (/chat)

The Chat feature allows students to interact with each other through messages. It can be useful for class-wide collaboration with disrupting the natural flow of the class.

- Virtual Bar

The virtual bar allows for the use of the formbar without the LEDs, and allows teacher to easily access the formbar lessons while being up to terms with the students. This allows for better communication, as well as control from the teachers end, seeing which students co-operate, and who doesn't.

***

### Teachers

- Control Panel (/controlpanel)

The control panel is used as a way to start polls and manage student permissions. As time goes on teachers will gain more features to improve their and the student's classroom experience.  

Each class has a class code which is a four digit key provided at the top of the control panel page. This is used for students who are to join the class on the /selectclass page.

__**Starting a Poll**__

When you start a poll you are able to select the number of responses it will take, if it will take a text response alongside these, and the prompt which will inform students of the question at hand.

By hitting the labeled "Change Question Names" button you will be prompted with a text box for each response you want. Leaving these blank will result in them being generic letters, but you can use this to have far more insightful responses to a problem. 

**Help Tickets**

Under the help tickets tab of the control panel you can see a list of calls for help from students. It displays an (optional) reason, the person who sent it, and the time it was sent.

These can be used to avoid the hassle of looking for raised hands, or for seeing which students "raised their hand" first.

**Starting A Lesson**

Under the Start A Lesson tab of the control panel you'll be met with a text box. In there you can input anything in CSV format to be displayed at */lesson*. 

The format is *"header, 1, 2, 3, 4, etc..."* after a line break a new section will be created, you can enter as much content as you want, every comma will create a new line in the lesson display.

From the /lesson page the lesson you submitted will be visible to everyone in your class.

**Filters and Sorts**

The check boxes present throughout the control panel are a series of filters and sorts. These can be used to filter through and or sort students via specific parameters which you can see next to the check box. 



***

### Quizzes

**Making a Quiz (Teachers only)**

In */makeQuiz* or from the *Create A Quiz* button on the home page you will be met with a text box. In this text box you can create a quiz from csv data. There is also a number box for setting the maximum score you can earn on the quiz.

The format for this csv data is [question, correct answer index, answer1, answer2, answer3, etc...] you can include any answer and the index will always start at 1 as opposed to 0 for maximum usability. 

**Taking the Quiz**

Under /quiz you will be a met with a list of all the questions, in this list you can select a number of answers corresponding to each question. 

Once you take the quiz you will see your score upon hitting the submit button. 

**Other Quiz Features**

Using the query parameter on */quiz*, *?question=random*, you will receive a random question from the quiz.

You can also enter the index of a question using *?question=(index of question)* this will return the question of the index you entered. (Ex: *?question=0* will return the first question of the quiz)

***

### Class Setup

**New Class Creation**

- /createclass

Creating a class involves the use of our database to store class data and create a class object. We use this class object to store the data of each classroom as it's own entity. This will allow the formbar website to be used in multiple classrooms around the globe. 

**Joining a Class**
- /selectclass

 Every class has a code which can be shared by the teacher (accessed via the control panel) all a student needs is that code to enter a class.