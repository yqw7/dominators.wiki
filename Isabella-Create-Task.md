## Description
Quiz on key concepts and topics covered in classes listed on our website

## Requirements
### User Input
* Selection of answers in the quiz
### Use of List
* List of correct and incorrect answers 
### Procedures Purpose
* Name: function
### Output
* Correct/Incorrect

## 3a)
### i. Describes the overall purpose of the program
The overall purpose of the program is to make a quiz that tests on key concepts in different classes.

### ii. Describes what functionality of the program is demonstrated in the video
The program quizzes the user's knowledge on important concepts covered in each class.

### iii. Describes the input and output of the program demonstrated in the video
Input is the answer choice the user chooses, output is the number of correct answers. 

## 3b)
### i. The first program code segment must show how data has been stored in the list.
``` 
answers: {
                    a: "Franklin D. Roosevelt",
                    b: "George Washington",
                    c: "William Henry Harrison",
                    d: "James Buchanan"
                },
```
### ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose.
```
correctAnswer: "a"
```

### iii. Identifies the name of the list being used in this response
answers

### iv. Describes what the data contained in the list represent in your program
strings which are then turned into integers
The answer choices are strings and are stored under the letters "a", "b", "c", and "d"

### v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently if you did not use the list
If I wrote it without the list, it would be harder to store the answer choices and recall them to choose the right one

## 3c)
### i. The first program code segment must be a student-developed procedure that:
Defines the procedure’s name and return type (if necessary)
Contains and uses one or more parameters that have an effect on the functionality of the procedure
Implements an algorithm that includes sequencing, selection, and iteration
```
function showResults(){
            const answerContainers = quizContainer.querySelectorAll('.answers');
            let numCorrect = 0;
            myQuestions.forEach( (currentQuestion, questionNumber) => {
                const answerContainer = answerContainers[questionNumber];
                const selector = `input[name=question${questionNumber}]:checked`;
                const userAnswer = (answerContainer.querySelector(selector) || {}).value;
                if(userAnswer === currentQuestion.correctAnswer){
                    numCorrect++;
                    answerContainers[questionNumber].style.color = 'lightgreen';
                }
                else{
                    // color the answers red
                    answerContainers[questionNumber].style.color = 'red';
                }
            });
            resultsContainer.innerHTML = `${numCorrect} out of ${myQuestions.length}`;
        }
```
### ii. The second program code segment must show where your student-developed procedure is being called in your program.
healthy(list)
###iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program
It calculates the total number of correct answers from the quiz
### iv. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.
The algorithm adds up the correct and incorrect questions collected from the user input (selected answer choices) and outputs the user's total score.

## 3d)
### i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.
First call:
```
if(userAnswer === currentQuestion.correctAnswer){
                    numCorrect++;
                    answerContainers[questionNumber].style.color = 'lightgreen';
                }
```
Second call:
```
else{
                    answerContainers[questionNumber].style.color = 'red';
                }
```
### ii. Describes what condition(s) is being tested by each call to the procedure
Condition(s) tested by the first call:

The first call checks if the answer is correct and adds one to the count of correct answers.

Condition(s) tested by the second call

The second call tests if the answer is incorrect.

### iii. Identifies the result of each call
Result of the first call: The first call will result in the program adding one to the count of correct questions

Result of the second call: The second call will result in the program not adding one to the count of correct questions

## [Video](https://www.loom.com/share/32ad333701aa4cc3b7652b88ed94b824)
