# Create Task Idea
Our idea is to add onto the search bar, making the option to filter through the variety of classes using a set of categories like subject, teacher, etc. Although the outlook of our finished project is more complicated than what College Board wants us to do, it is intended to meet all of the requirements 

# Example

![](https://github.com/yqw7/dominators/blob/main/static/FiltersExample.png)

# Requirements
**User Input**
- The search bar and filter options (which will be clickable boxes) are user input via typing/clicking

**Use of list/collection type**
- Use of dictionary in order to be able to filter through elements

**Procedures purpose**
- Name: filterSelection
- Return type: Text
- Parameters: selected filter options

**Algorithm**
- Includes selection via eliminating items not included in the filter

**Output**
- Filtered classes based on user input

# Video
[https://youtu.be/9fYa0TLMBws](https://youtu.be/9fYa0TLMBws)

# Written Responses
### 3a
|  i  | ii  | iii |
| --- | --- | --- |
| Describes the overall purpose of the program | Describes what functionality of the program is demonstrated in the video | Describes the input and output of the program demonstrated in the video |
| The overall purpose of the program is to filter through the various classes based on certain tags such as subject, AP, and honors to make it easier for users to find the desired class. | The video demonstrates filtering the classes based on what filter option is selected. There are 5 given options (tags) to chose from, each of which display their own list of classes. Each class falls into one or more categories. When a certain tag is selected, it will display to the user a box containing an image of the class as well as its name. | The input of the program would be a user input, in this case clicking one of the buttons. The output would be a certain amount of classes, depending on how many fit the tag selected. 

### 3b

i) The first program code segment must show how data have been
stored in the list. 

![](https://github.com/yqw7/dominators/blob/main/static/createTask(Calissa)/Screen%20Shot%202022-02-27%20at%209.00.18%20PM.png?raw=true)

ii) The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose. 

![](https://github.com/yqw7/dominators/blob/main/static/createTask(Calissa)/Screen%20Shot%202022-02-27%20at%209.03.52%20PM.png?raw=true)

Then, provide a written response that does all three of the following: 
|  iii  | iv | v |
| --- | --- | --- |
| Identifies the name of the list being used in this response| Describes what the data contained in the list represent in your program | Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list |
| The name of the array is classList, making it easy to recognize| The data represented represents the each of the classes, AP CSP, HPOE, and APSA. | Without an array, it would be much harder to try and filter through each of the classes and add the "show" class to it. In addition, it makes it easy for the programmer to see what classes the procedures are searching through and add or delete things from the array. | 

### 3c
i) The first program code segment must be a student-developed
procedure that: 
- Defines the procedure’s name and return type (if necessary)
- Contains and uses one or more parameters that have an effect
on the functionality of the procedure
- Implements an algorithm that includes sequencing, selection,
and iteration 

![](https://github.com/yqw7/dominators/blob/main/static/createTask(Calissa)/Screen%20Shot%202022-02-27%20at%209.01.00%20PM.png?raw=true)

ii) The second program code segment must show where your
student-developed procedure is being called in your program.

![](https://github.com/yqw7/dominators/blob/main/static/createTask(Calissa)/Screen%20Shot%202022-02-27%20at%209.01.58%20PM.png?raw=true)


|  iii  | iv | 
| --- | --- | 
| Describes in general what the identified procedure does and how it contributes to the overall functionality of the program | Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it. | 
| The procedure determines wether or not a certain tag has been selected (via user input by clicking one of the buttons). If it is selected, the function adds the "show" class to the element (the box/class). It does this through the addClass function, which contains 2 arrays, 1 for className which sets the value of a class attribute to an element, and one for name. If a tag is not selected, it will remove the "show" class using the removeClass function, which takes off the "show" tag so the element is hidden. | The first function, filterSelection, determines wether or not to add the "show" class to the element. It does this by first searching for each filterDiv (classes) using a for condition, then it determines wether it contains the tag selected using an if condition to add or removes the "show" class. If the element does not have the tag selected, it will use the function removeClass, which contains 2 arrays, 1 for className which sets the value of a class attribute to an element, and one for name. It removes the "show" class from arr1. If the element does contain the tag, it will use the addClass function which has the same arrays as removeClass, but instead adds the "show" class to arr1.|

### 3d

i)
| First call | Second call |
| --- | --- |
| The class "show" is added to the element  | The class "show" is removed from the element |

ii)
| Condition in first call | Condition in second call |
| --- | --- |
| The procedure determines wether the element contains any of the tags selected | The procedure determines wether the element does not have any of the tags selected | 

iii)
| Result of first call | Result of second call |
| --- | --- |
| The classes containing the selected tag with gain the "show" class, and then will be displayed to the user | The classes not containing the selected tag will lose the "show" class, and then will be hidden from the user | 

