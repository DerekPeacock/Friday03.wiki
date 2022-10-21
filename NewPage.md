# CW1 Assessment
## by Derek Peacock 

## Song List App
This is a basic console application that will emulate the main features of a music streaming service such as Spotify or Apple Music. The basic application is able to store a list of song objects. Each song object can store the artist’s name, the song title and the current number of times the song has been played.  
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a new song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays

## Testing
### Main Menu and Add Song
![Menu Screenshot](https://github.com/DerekPeacock/Friday13/blob/main/images/MenuScreenshot.png)

### Black Box Tests on Menu Choice
I need to test all the values 1 to 5 and a value less thatn1 and grater than 5, and
a value that is not an integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Song Called | Print All called | ok |
| Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok |
| Menu Choice | choice = 5 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = 6 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation


