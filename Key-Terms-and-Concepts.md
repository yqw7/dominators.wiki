# Hassan and Calissa

### Binary/Hexadecimal, Bit, Nibble, Byte

| Binary | Hexadecimal | Bit | Nibble | Byte | 
| -----------  | ----------- | ----------- | ----------- | ----------- |
| Binary is the building block of computers. It consists of 1s and 0s, each representing on and off respectively. | Hexadecimal uses base 16 to simplify how binary is represented. It goes through 0-9 to represent 0-9, then A-F represent 10-15. | A bit is the smallest unit of digital storage | A nibble is 4 bits or 1/2 of a byte | A byte is 8 bits |

|Example:|
| ------- | 
| ![](https://github.com/yqw7/dominators/blob/main/static/BinaryExample.png?raw=true) | 

### Data and Data Abstraction

| Data | Data Abstraction | 
| -----------  | ----------- | 
| Data is an input or output of an application and is stored in or used by a computer | Simplifies code by deleting unnecessary details and makes the data easier to understand/use |   

Example:
 ``` 
function toggleInfo() {
        const a = document.getElementById("checkboxA");
        
        <!-- Binary -->
        if (a.checked) {
            document.getElementById("binary").innerHTML = 'Binary is the building block of computer software. Binary consists of 0 and 1, representing off and on respectively'
        } else {
            document.getElementById("binary").innerHTML = ''
        } 
```

### Lossless and Lossy

| Lossless | Lossy | 
| -----------  | ----------- | 
| A type of data compression that allows the data to be perfectly reconstructed   | A type of data compression that discards certain data from the original file that is deemed unnecessary |   

| Example: |
| -------- |
| ![](https://github.com/yqw7/dominators/blob/main/static/lossless%20vs%20lossy.png?raw=true) |

### Metadata

| Metadata | 
| -----------  | 
| Data about data. In other words, data embedded within a file to provide more info about this file |    

| Example: |
| ---------- |
| <img src="https://github.com/yqw7/dominators/blob/main/static/metadata_webpage.png?raw=true" width="400" height="300"/> | 

### Computer Network, Parallel Computing, and Distributed Computing 

| Computer Network | Parallel Computing | Distributed Computing | 
| -----------  | ----------- | ----------- | 
| Consists of 2 or more computers and share data/resources with each other | Parallel computing/processing uses multiple processors to complete a task  | Distributed computing uses multiple computers to process code |   

| Example: |
| -------- |
| ![](https://www.oreilly.com/library/view/distributed-computing-in/9781787126992/assets/e1153739-f551-4f1f-a44a-8effcd193099.png) |

### Protocol, TCP/IP, HTTP, GET, POST

| Protocol | TCP/IP | HTTP | GET | POST | 
| -----------  | ----------- | ----------- | ----------- | ----------- |
| Tells computers how to use data (like how JPG tells a computer that it is an image) | **T**ransmission **C**ontrol **P**rotocol establishes a connection between the host and destination, splits the data into parts, reassembles the data,  and doesn't end connection until transfer is complete | **H**ypertext **T**ransfer **P**rotocol is used to tell a web browser how to connect and communicate with a web server | GET is a way for a web browser to request information from a web server | POST is the opposite of GET in which it sends information from a web browser to a web server |

| Example: |
| -------- |
| ![](https://github.com/yqw7/dominators/blob/main/static/Protocol%20Example.png?raw=true) |

### Library, Dependencies, Import

| Library | Dependencies | Import | 
| -----------  | ----------- | ----------- | 
| A collection of prewritten code (ex: functions) that a program can reference to make code easier to write and read | An item from a library or code that is required for another function or piece of code to run | A way to allow access to external code |  

Example:
```
# import "packages" from flask
import requests
from __init__ import app
from redditapi import getRedditData

from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response, Flask
from flask_restful import Api, Resource
from crud.model import Users
from __init__ import app
#from wikipedia import requests
from templates.nicolas.gameapi import api_bp
from crud.app_crud import app_crud
from aboutus import aboutus
from crud.app_crud_api import app_crud_api

```
### Web API, REST, FETCH, Async, Request, Response

| Web API | REST | FETCH | Async | Request | Response |
| -----------  | ----------- | ----------- | ----------- | ----------- | ---------- |
| Web **A**pplication **P**rogram **I**nterface allows an application to talk to another application | **Re**presentational **S**tate **T**ransfer is a way computers on the internet  define standards for communication | FETCH fetches data from an external source to be used by a program | Allows the rest of the program to run while the data is fetched to reduce loading times  | Sending a request to another computer for data  | Response by sending data requested by another computer  |

Example: 
```
@app.route('/calissa/')
def calissa():
    url = "https://burgers1.p.rapidapi.com/burgers"

    headers = {
        'x-rapidapi-host': "burgers1.p.rapidapi.com",
        'x-rapidapi-key': "d7c8c8031emshc7982f51947d6d4p19192fjsnc28f123f5152"
    }

    response = requests.request("GET", url, headers=headers)
    text = response.json()
    return render_template("calissa.html", text=text)
```
### Blueprints

| Blueprints | 
| -----------  | 
| Reduces merge conflicts and organizes files | 

Example:
```
# import "packages" from flask
import requests
from flask import Blueprint, render_template
from __init__ import app

#from wikipedia import requests
# create a Flask instance
aboutus = Blueprint('aboutus', __name__)

@app.route('/Ethan/')
def stub2():
    url = "https://api.kuroganehammer.com/api/characters"


    response = requests.request("GET", url)
    text = response.json()
    return render_template("/ethan/Ethan.html", text=text)

@app.route('/smashapi/')
def smashapi():
    url = "https://api.kuroganehammer.com/api/characters"


    response = requests.request("GET", url)
    text = response.json()
    
    return render_template("ethan/smashapi.html", text=text,)

@app.route('/calissa/')
def calissa():
    url = "https://burgers1.p.rapidapi.com/burgers"

    headers = {
        'x-rapidapi-host': "burgers1.p.rapidapi.com",
        'x-rapidapi-key': "d7c8c8031emshc7982f51947d6d4p19192fjsnc28f123f5152"
    }

```

### MVC

| MVC | 
| -----------  | 
| **Model** **V**iew **C**ontroller is an easy way to understand how websites handle user interactions |     

| Example: |
| -------- | 
| <img src="https://github.com/yqw7/dominators/blob/main/static/MVC%20Example.png?raw=true" width= "450px" height= "500px"/>

### Code Sequence, Procedures/Functions, Procedural Abstraction 

| Code Sequence | Procedures/Functions | Procedural Abstraction | 
| -----------  | ----------- | ----------- | 
| The order in which a program runs code | A procedure, is called to preform a task. A function is called to preform a task and returns an output | A detailed description of how we want a program to function so that it can be easily understood and modified accordingly |

Example:
```
def programA ():
  a = 1
  while (a < 11):
    print(a)
    a = a + 1
programA()
```

### OOP, Class, Attribute, Method, Object

| OOP | Class | Attribute | Method | Object | 
| -----------  | ----------- | ----------- | ----------- | ----------- |
| **O**bject **O**riented **P**rogramming allows items to contain classes and objects | Written by a programmer in a defined structure that sets properties and methods common to all | Modifiable pieces of data that show more info about an object or class | A procedure associated with a message and an object, it is part of an object | A variable, data structure, function, or method that has a specific identity and behavior | 

Example:
```
<div class="box py-lg-3 bg-light">
        <div class="slideshow-container">
            <div class="mySlides">
                <img src="https://github.com/yqw7/dominators/blob/main/static/apcspphotos/Screen%20Shot%202022-01-13%20at%209.49.00%20PM.png?raw=true" style="width:800px; height:450px;">
            </div>

            <div class="mySlides">
                <img src="https://github.com/yqw7/dominators/blob/main/static/apcspphotos/Screen%20Shot%202022-01-13%20at%209.49.41%20PM.png?raw=true" style="width:800px; height:450px;">
            </div>

            <div class="mySlides">
                <img src="https://github.com/yqw7/dominators/blob/main/static/apcspphotos/Screen%20Shot%202022-01-13%20at%209.50.10%20PM.png?raw=true" style="width:800px; height:450px;">
            </div>
        </div>
```

### CRUD

| CRUD | 
| -----------  | 
| **C**reate, **R**ead, **U**pdate, **D**elete are the base instructions for all files |

| Example: |
| -------- |
| <img src="https://github.com/yqw7/dominators/blob/main/static/CRUD%20example.png?raw=true" width="650" height="400"/>  

### Sort, Search-Linear, Search-Binary

| Sort | Search-Linear | Search-Binary |
| -----------  | ----------- | ---------- |
| The process of organizing a dataset to a desired order | Linear search will search through each item one by one. This can take a while to find desired item if the list is long | Jumps to the middle of a dataset and creates two bounds, it then searches one of the bounds by finding the middle of that bound. This continues until the desired item is found |

| Example: |
| -------- |
| ![](https://www.geeksforgeeks.org/wp-content/uploads/Binary-Search.png) |