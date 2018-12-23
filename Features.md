# Variables
The main feature of this calculator is the use of variables, there is a text area in the left side of the interface in which the user can define variables this way:

`PI = 3.14159`

Each variable can be separated by a semicolon ';' or by a line break, the variables name must not contain numbers, the variables name are case sensitive, and if a variable is declared multiple times the last declaration will define its value.

# Save & Load
The information of **Calcue** can be loaded and saved from/to a plain text file with the .calc extension, you can use your favorite text editor for making your own .calc file, it should have this structure:

```
<Variables>  
variableOne = 1  
variableTwo = 2  
variableThree = 3  
<Operations>  
variableOne + variableTwo  
variableThree + variableOne  
```

# Details

## The history
The _Show History_ button will display all the functions' history in the variables' text area, you can go back to your variables definition pressing the button one more time.

The interface has a dark and light theme and a expanded and compacted version, you can change those in the _Options_ tab.

## Shortcuts
* ESC: Minimizes the program  
* UP: Goes to the previous function  
* DOWN: Goes to the next function  
* Ctrl + O: Open a new file  
* Ctrl + S: Save the current file  
