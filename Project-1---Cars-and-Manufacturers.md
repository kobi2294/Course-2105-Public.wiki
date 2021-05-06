# Project 1 - Cars and Manufacturers
## Overview
### Step 1
1. Create entity classes `Car`, `Manufacturer`
2. Create static Class `DataReader` 
    - Method: `IEnumerable<Car> GetAllCars()`
        * use `File.ReadAllLines` to open the file and get all its text as `string[]`
        * create a helper string extension method `Car ToCar(this string source)`
    - Method: `IEnumerable<Manufacturer> GetAllManufacturers()`
        * use `File.ReadAllLines` to open the file and get all its text as `string[]`
        * create a helper string extension method `Naufacturer ToManufacturer(this string source)`
### Step 2
1. In the main program create an endless loop that shows a menu and then reads the user choice
2. Collect user choice using `Console.Readline`
3. And then point to the proper function according that whatever the user has selected
    - Please use `switch case` to choose the proper function
4. **NOTE** - we do not store all the data in memory, but rather read it from `DataReader.GetAll*()` every time we need to run a query. We treat the files like databases so we read from them again whenever data is required

### Step 3 - Option 1: List of all manufacturers
1. Present a list of all manufacturers sorted by the name

### Step 4 - Option 2: List of all vehicles of a specific manufacturer
1. Present a list of all manufacturers, only names and index, sorted by name
2. Ask the user to select manufacturer by index
3. Present a list of all cars of this manufacturer ordered by model name and then by number of cylinders

### Step 5 - Option 3: Number of cars per MFG
1. Present a list of all Mfgs names
2. Next to each name, show the number of cars

### Step 6 - Option 4: Best cars of each MFG per countery
1. Present a list of distinct countries with index
2. Ask the user to select a country by index
3. Show a list of manufacturers in that country
4. Under each MFG present the 3 cars with the highest Combined FE of the MFG. For each car present the Model, Year, and Combined FE
5. You can use `Console.ForegroundColor` property to present the manufacturer title in one color and the cars in another color

### Step 7 - Option 5: General "Most"s
1. Present the car with the lowest Combined FE (with a proper title)
2. Present the Avarage City FE
3. Present the Number of different countries the manufacturers come from
4. Present the Mfg with the highest avarage combined FE.
    - Note - this is a little tricky, What we are testing here is the avarage combined FE of all cars of each specific manufacturer, and then we select the manufacturer where that number is the highest.





