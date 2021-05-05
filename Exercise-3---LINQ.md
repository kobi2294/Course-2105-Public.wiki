# Exercise 3 - LINQ
## Level 1
### Question 1
Take the following string `"Davis, Clyne, Fonte, Hooiveld, Shaw, Davis, Schneiderlin, Cork, Lallana, Rodriguez, Lambert"` and give each player a shirt number, starting from 1, to create a string of the form: "1. Davis, 2. Clyne, 3. Fonte" etc

### Question 2
Take the following string `"Jason Puncheon, 26/06/1986; Jos Hooiveld, 22/04/1983; Kelvin Davis, 29/09/1976; Luke Shaw, 12/07/1995; Gaston Ramirez, 02/12/1990; Adam Lallana, 10/05/1988"` and turn it into an IEnumerable of players in order of age (bonus to show the age in the output)

### Question 3
Take the following string `"4:12,2:43,3:51,4:29,3:24,3:14,4:46,3:25,4:52,3:27"` which represents the durations of songs in minutes and seconds, and calculate the total duration of the whole album. 
* Hint: Use `Timespan.Parse` to convert the string into `TimeSpan`

### Question 4
Create an enumerable sequence of strings in the form `"x,y"` representing all the points on a 3x3 grid. e.g. output would be: `0,0 0,1 0,2 1,0 1,1 1,2 2,0 2,1 2,2`

### Question 5
Take the following string `"00:45,01:32,02:18,03:01,03:44,04:31,05:19,06:01,06:47,07:35"` which represents the times (in minutes and seconds) at which a swimmer completed each of 10 lengths. Turn this into an IEnumerable of TimeSpan objects containing the time taken to swim each length (e.g. first length was 45 seconds, second was 47 seconds etc)

### Question 6
Take the following string `"2,5,7-10,11,17-18"` and turn it into an IEnumerable of integers: 2 5 7 8 9 10 11 17 18