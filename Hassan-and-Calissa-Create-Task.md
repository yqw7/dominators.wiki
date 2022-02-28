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

# Written Responses
### 3a
|  i  | ii  | iii |
| --- | --- | --- |
| Describes the overall purpose of the program | Describes what functionality of the program is demonstrated in the video | Describes the input and output of the program demonstrated in the video |
| The overall purpose of the program is to filter through the various classes based on certain tags such as subject, AP, and honors to make it easier for users to find the desired class. | The video demonstrates filtering the classes based on what filter option is selected. There are 5 given options (tags) to chose from, each of which display their own list of classes. Each class falls into one or more categories. When a certain tag is selected, it will display to the user a box containing an image of the class as well as its name. | The input of the program would be a user input, in this case clicking one of the buttons. The output would be a certain amount of classes, depending on how many fit the tag selected. 

### 3b

i) The first program code segment must show how data have been
stored in the list. 

'''
code
'''

ii) The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose. 

'''
code
'''

Then, provide a written response that does all three of the following: 
|  iii  | iv | 
| --- | --- | 
| Identifies the name of the list being used in this response| Describes what the data contained in the list represent in your
program | Explains how the selected list manages complexity in your program
code by explaining why your program code could not be written, or
how it would be written differently, if you did not use the list |
| | | |

### 3c
i) The first program code segment must be a student-developed
procedure that: 
- Defines the procedure’s name and return type (if necessary)
- Contains and uses one or more parameters that have an effect
on the functionality of the procedure
- Implements an algorithm that includes sequencing, selection,
and iteration 


'''

filterSelection("all")
    function filterSelection(c) {
        var x, i;
        x = document.getElementsByClassName("filterDiv");
        if (c == "all") c = "";
        // Add the "show" class (display:block) to the filtered elements, and remove the "show" class from those not selected
        for (i = 0; i < x.length; i++) {
            removeClass(x[i], "show");
            if (x[i].className.indexOf(c) > -1) addClass(x[i], "show");
        }
    }

    // Show filtered elements
    function addClass(element, name) {
        var i, arr1, arr2;
        arr1 = element.className.split(" ");
        arr2 = name.split(" ");
        for (i = 0; i < arr2.length; i++) {
            if (arr1.indexOf(arr2[i]) == -1) {
                element.className += " " + arr2[i];
            }
        }
    }

    // Hide elements that are not selected
    function removeClass(element, name) {
        var i, arr1, arr2;
        arr1 = element.className.split(" ");
        arr2 = name.split(" ");
        for (i = 0; i < arr2.length; i++) {
            while (arr1.indexOf(arr2[i]) > -1) {
                arr1.splice(arr1.indexOf(arr2[i]), 1);
            }
        }
        element.className = arr1.join(" ");
    }

'''

ii) 

'''
 <button class="btn active" onclick="filterSelection('all')"> Show all</button>
        <button class="btn" onclick="filterSelection('AP')"> AP</button>
        <button class="btn" onclick="filterSelection('Honors')"> Honors</button>
        <button class="btn" onclick="filterSelection('STEM')"> STEM </button>
        <button class="btn" onclick="filterSelection('fineArt')"> Fine Arts </button>

'''



|  iii  | iv | 
| --- | --- | 
| Describes in general what the identified procedure does and how it contributes to the overall functionality of the program | Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it. | 
| The procedure determines wether or not a certain tag has been selected (via user input by clicking one of the buttons). If it is selected, the function adds the "show" class to the element (the box/class). It does this through the addClass function, which contains 2 arrays, 1 for className which sets the value of a class attribute to an element, and one for name. If a tag is not selected, it will remove the "show" class using the removeClass function, which takes off the "show" tag so the element is hidden. | The first function, filterSelection, determines wether or not to add the "show" class to the element. It does this by first searching for each filterDiv (classes) using a for condition, then it determines wether it contains the tag selected using an if condition to add or removes the "show" class. If the element does not have the tag selected, it will use the function removeClass, which contains 2 arrays, 1 for className which sets the value of a class attribute to an element, and one for name. It removes the "show" class from arr1. If the element does contain the tag, it will use the addClass function which has the same arrays as removeClass, but instead adds the "show" class to arr1.   |