## Day 05 - LINQ Project
### Projects:
|     |     |
| --- | --- |
| [Project 1 solution](https://github.com/kobi2294/Course-2105-Public/tree/main/Day%2005/Project1Solution/Project1Solution) | A solution to project 1 | 

### Some words about the project solution
* I emphasized the **Seperation of Concerns** and the principle of **Single Responsibility**. 
* In the `Program.cs` file we only write the main program flow, but we do not do any of the following: 
    - Read or write from the console (this is **GUI** concern)
    - Read or write from files (this is **Data Access** concern)
    - Perform calculations or algorithms (this is **Logic** concern)
* Instead we seperated each concern into a different class
    - The **GUI** concern is **Decoupled** into the class `ConsoleHelper`. This is the only place that "knows" that we are working with the console for interaction with the user
    - The **Data Access** concern is **Decoupled** into the class `DataReader`. This is the only place that "knows" that we store the data in files on the disc
    - The **Logic** concern is **Decoupled** into the class `Api`. This is the only place that "knows" how to calculate each result
    - The **Flow** concern is **Decoupled** into the class `Program` (which serves as a **controller** here).

