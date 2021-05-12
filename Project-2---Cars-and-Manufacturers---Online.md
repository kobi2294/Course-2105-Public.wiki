# Project 2 - Cars and Manufacturers
## Overview
In this project we will translate what we did in Project 1 into a web api
### Step 1
- Create a Web API project and configure it to run with no browser
- Create the `Car` and `Manufacturer` entities from **Project 1** with the following differences:
    - Use records
    - Add a `GUID` Id property to the Car entity
- Add the files from project 1 to your project
    - Remember to mark the files as "Content" and "Copy if newer"

### Step 2
- Create a service that replaces the `DataReader` in project 1
    - The service should expose 2 methods: `GetAllCars` and `GetAllManufaturers`
    - The methods should return Tasks
    - The methods should open the file and read from it every time they are called (so nothing is stored in memory)
    - The service should also attach a unique id for each car that it reads

### Step 3
- Should user the service from Step 2 to load the cars and manufacturers, but only lazily when they are first required
- Create a User entity with user name, first name, and last name
- Create a UserCar entity that links between user and car, it should have 2 properties: Username CarGuid.
- Create a repository service that holds in memory and allow to get all complete lists, and single items per id
    - All the cars (and specific car from guid)
    - All the manufactirers (and specific manufacturer by name)
    - All the users (and specific user by username)
    - All the UserCar entities
- Implement CRUD operations for User
    - Add User (but only if the username is not already used)
    - Modify User
    - Delete User
    - GetAllUsers
    - GetUserByName(username)
- Implement operations for UserCar
    - Add UserCar (only if it does not already exist, only if the user exists, only if the car exists)
    - Remove UserCar
    - Get All Cars of User
    - Get All Users of Car

### Step 4
* Add 4 controllers: Cars, Manufacturers, Users, UserCars
* Cars 
    - implement Get all Cars
    - implement Get specific Car
* Manufacturers
     - implement Get all manufactures
     - implement Get manufacturer by name
* Users
     - Get specific user
     - Add new user
     - Delete user
- UserCars
     - Add UserCar
     - Remove UserCar
     - Get Cars of User (api/usercars/{username}

### Step 5
- Add CurrentUser service that holds the User object of the current user
    - CurrentUser service should hold a property of type User with the current user
    - CurrentUser service should hold a list of UserCar of the current user
- Add UserMiddleware that reads the username from the header and then loads the user object into the CurrentUser service
    - Pull the username from the heaer
    - Use Repository service to populate the 2 properties

### Step 6
- In the controller that returns all the cars, return only the cars of the current user

### Step 7 - Bonus
- Add query variables to the GetAllCars controller, so that we can get list of cars that belong to specific manufacturer

