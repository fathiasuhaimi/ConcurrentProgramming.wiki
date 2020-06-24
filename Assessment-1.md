### Group Members

<table style="width:100%">
  <tr>
    <th>Name</th>
    <th>Matriculation number</th>
    <th>Responsibility</th>
    <th>Contributions</th>
  </tr>
  <tr>
    <td>Nursyafiqah binti Mohd Sarwani</td>
    <td>17072327/1</td>
    <td>Programmer</td>
    <td>Create project schedule, Create Flowchart, Develop function to end the game after a number of seconds based on user input</td>
  </tr>
  <tr>
    <td>Nur Farliana Binti Abdul Rahim</td>
    <td>17182473/1</td>
    <td>Programmer</td>
    <td>Project Planning, Develop the GUI to accept user input, Develop the function to display the thread ID that adds edge between coordinates</td>
  </tr>
  <tr>
    <td>Fathia binti Suhaimi</td>
    <td>17156631/1</td>
    <td>Programmer</td>
    <td>Project Planning, Task allocation, Developed user input and input validation, Generate random coordinates, Implementing locking mechanism to select two random points to add edge between them </td>
  </tr>
  <tr>
    <td>Zamil bin Zainol</td>
    <td>17150138/1</td>
    <td>Programmer</td>
    <td>Project Planning </td>
  </tr>
  <tr>
    <td>Shakir Aizat bin Shahaimin</td>
    <td>17197822/1</td>
    <td>Programmer</td>
    <td>Program Design</td>
  </tr>
  <tr>
    <td>Rohaimi bin Roslan</td>
    <td>17114897/1</td>
    <td>Programmer</td>
    <td>Deciding Tool Selection</td>
  </tr>
</table>             

### Project Planning
#### Project Objective
- To create a game that implements multithreading.

#### Project Deliverables 
- Game implements multithreading
- User is able to input 3 numbers 
- Game shall create random points in a region based on the input by user
- Game shall create threads based on the input by the user 
- Each thread will form an edge between two points without overlapping
- Game shall if the thread fails to form an edge after 20 attempts or if number of seconds inputted by user has passed 
- Game shall display the number of edges formed by each thread 

#### Project Schedule/ Activities 
- Game Design
- Game Development 
- Game Testing 
- Game Deployment

<img src="https://1.bp.blogspot.com/-giZXWWxjsIA/XvIBBbQerAI/AAAAAAAAAPs/egSzdvHgvUwydPHNrG8dvoEkYjH9VLi3QCNcBGAsYHQ/s1600/WhatsApp%2BImage%2B2020-06-23%2Bat%2B12.05.14.jpeg" alt="gantt chart">

### Selection of Development Tools
- IDE : Netbeans
- Github
- Programming Language : Java 

### Progress of Project
- Find team members and allocate task for each of them.
- Deciding on the game.
- Decide suitable tool and language for the development of program.
- Identify the objective and deliverables of the project.
- Create Gantt Chart for project schedule.
- Decided Github as our collaboration tool of development.
- Recorded the short demo video on the progress and planning of the project.

100% of the project has been developed which includes : 
- Getting and validating the user input 
- Creating random points based on user input 
- Create number of threads based on user input
- Pick two random points and adding edge between the two edges
- Running the program for m seconds as this method did not work before.
- Get all the t threads to create the edges by inspect their ID.




### Program Design
   This program is about a multithreading game that will accept three arguments n, t, and m where n>>t. After that, a points is created randomly in a 1000 x 1000 region. A t threads will launch randomly by pick a pair of points to add an edge between them. The game stop after running for m seconds, or when any one thread has failed to form a single edge after 20 attempts. The game will display the number of edges each thread was successfully created.

#### Flowchart
<img src="https://1.bp.blogspot.com/-9fwhXsIQDdE/XsZzjW8vEQI/AAAAAAAAANs/jp56vOMA_5MP45khpGDn6Tja8DKFSzRzQCNcBGAsYHQ/s1600/WhatsApp%2BImage%2B2020-05-21%2Bat%2B20.25.48.jpeg" alt="flowchart">

#### Implementation 

**1. User Input**<br>
To get the user input from the user, the `Scanner` class was used. An object of the `Scanner` class was created in the main class of the program and the method `nextInt()` was used to read 3 Integer values from the user. One of the requirements of the user input was the number of points should be greater than the number of threads created. To solve this, a `while` loop was used to check the value inserted by the user. If the user inputs an invalid integer value, the program will enter the `while` loop which will keep prompting the user to enter the correct value. The program exits the `while` loop after the user inputs a valid value. <br><br>
**2. Generating Random Coordinates**<br>
A class called `coordinate` with attributes for the x-coordinate and y-coordinate was created. To create the random points, a method `createPoints` which takes in an integer and returns a `List` was created. In this method, a `List` of object `coordinate` is created to store the created points. The method `nextDouble()` from the class `ThreadLocalRandom` is used to create the random points of type Double. Th coordinates are stored in the `List`. <br><br>
**3. Selecting Points & Locking Mechanism**<br>
A class called `SelectPoints` which implements the `Runnable` interface is created to select random points and create and edge between them. For the locking mechanism to prevent race conditions, an `Arraylist` is synchronized using `Collections.synchronizedList()`. In the `run()` method, the program selects random points in the list that contains the randomly generated points and adds them to a new `List` created within the class. A `for` loop is created within a `try` statement. Inside the loop, to select random points , a `Random` class is used to create random values. The random values represent the index values within the original `List` containing the generated points.The selected points are then removed from the original List and added into a new `List`. The system then prints out the pair of coordinates that have been selected to form an edge between them. If the program fails to select points the program will enter the `catch` statement which will end the game. <br><br>
**4. Creating Threads**<br>
In the main class, the threads are created based on the user input. The `ExecutorInterface` was used when creating the threads by using the `ThreadPool` to create threads. To end the game after an amount of seconds, `awaitTermination` is used. 
### Issues Encountered and Solutions
- Communication Issue. It is difficult to discuss and communicate within the group about progress of project. 
- Solution: create a whatsapp group so that we can discuss any problems or progress in details.
- Finding right person to make the demo video as the program progress was yet to be done and shared in group.
- Solution: Sharing the progress of the program and deciding on who was the right person to make the short video.
- Finding suitable application to record the short demo video.
- Solution: using Screencast-O-Matic software 
### Video 
[Demo Video](https://drive.google.com/file/d/13mzPMwZOjIbkkPlj7xPIeirWysb12mYE/view?usp=sharing)