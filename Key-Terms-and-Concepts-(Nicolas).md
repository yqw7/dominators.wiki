https://replit.com/@nicm21/Python-Hello-Series#procedury.py

- [x] **Binary/Hexadecimal, Bit, Nibble, Byte**
* Binary: Binary is a base 2 decimal (1s and 0s, on or off) system used and understood by computers
   - Bit: (binary digiit) The smallest unit of data in a computer containing a binary value
   - Nibble: 4-bit or half-byte binary unit used in computer technology 
   - Byte: 8-bit or 2-nibble binary unit used in computer technology 
* Hexadecimal: Hexadecimal is a base 16 decimal system used to represent 4 bits of binary data in a more readable form for humans
- [x] **Data, Data Abstraction**
* Data: In computing, data is information that is efficient in movement or processing (text, numbers, etc.).
* Data Abstraction: Data abstraction is a process of hiding irrelevant information in order to reduce complexity and focus on relevant information. An example of abstraction is the grouping and translation of bits into information like numbers, characters, and colors.
- [x] **Lossless/Lossy Compression**
* Lossless: Method of compression that involves no loss of data by "packing" data into a smaller file size.
* Lossy: Method of compression in which the file size is reduced by eliminating certain data from the file.
- [x] **Metadata**
* Metadata is data about data. For example, metadata for a file would be date created, file size, etc. as it is data that provides information about other data.
- [x] **Computer Network, Parallel/Distributed computing**
* Computer Network: Interconnected computing devices that communicate to exchange data between each other.
   - Parallel computing: Computing on a single device of multiple tasks at the same time to increase efficiency
   - Distributed computing: Computing on multiple devices to complete a single task efficiently
- [x] **Protocol, TCP/IP, HTTP, GET, POST**
* Protocol: Used in object-oriented programming that sets rules that allow devices to communicate with one another.
   - TCP/IP: Transmission Control Protocol/Internet Protocol, a set of communication protocols used to connect network devices on the internet. IP addresses act as the route for the exchange of data.
   - HTTP: Hypertext Transfer Protocol is a protocol which allows users to interact with websites through client and server data exchanges.
   - GET: Protocol to request data from a website
   - POST: Protocol which takes user inputs and sends the data to the server to be used. 
- [x] **Library, Dependencies, Import**
* Library: Collections of prewritten code / functions / procedures that can be used to optimize a task.
   - Dependencies: An essential library for the code to run (piece of code relies on another to run)
   - Import: An import is when you call upon a specific library to extract data from it to be used in your code.
'''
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
'''
- [x] **Web API, REST, FETCH, Async, Request, Response**
* Web API: An API or collection of data that can be accessed through the web using the HTTP protocol
   - REST: Representation State Transfer (RESTful API) A web API which allows for interaction with RESTful web services
   - FETCH: API method used in JavaScript to request from the network and load it into the HTTP website.
   - Async: Asynchronous, data that can be accessed without refreshing the webpage 
   - Request: User input sent to the server as parameters for specific data
   - Response: Using the request output the requested data back to the webpage
- [x] **Blueprints**
* Blueprints: Tool to organize app routes and name them specifically
- [x] **MVC**
* MVC: Model-view-controller, is a software design pattern that separates the user-interface from the data from the application logic.
- [x] **Code Sequence, Procedures/Functions, Procedural Abstraction**
* Code Sequence: Basic algorithm where steps are carried out and completed in a specific order to reach a desired goal.
* Procedures/Functions: Block of code that is called to perform a task and return and output as a result
* Procedural Abstraction: Understanding when to use a procedure and what it does but not completely understanding how it does it.
- [x] **OOP, Class, Attribute, Method, Object**
* OOP: Object-oriented programming, programming system that relies on classes and objects which can contain data or code.
   - Class: Code template for creating objects in OOP using parameters 
   - Attribute: A property of a class or object that stores data
   - Method: Procedure associated with a message and an object. Defines the behavior of an object.
   - Object: An object consists of methods and attributes that are the units of code for the process.
'''import re


class Palindrome:
    # palindrome initializer method
    def __init__(self, candidate):
        # input values
        self._candidate = candidate  # input string
        self._length = len(candidate)  # input length
        # analysis values
        self._is_a_palindrome = False  # initialize status
        self._az09 = re.sub(r'[^a-zA-Z0-9]', '', self._candidate)  # alpha numeric characters
        self._analysis = []  # array of tests
        self._tests = 0  # counter of tests performed
        # evaluate for palindrome
        self.is_palindrome()

    # palindrome tester method
    def is_palindrome(self):
        c = self._az09
        # Run loop from 0 to len/2 of string (middle is exit point)
        tests = int(len(c) / 2)
        for i in range(0, tests):
            front = c[i];
            back = c[len(c) - i - 1]
            if front.lower() == back.lower():
                self.logger(front, back, True)
                self._tests += 1
            else:
                self.logger(front, back, False)
                return
        self._is_a_palindrome = True
        return

    # palindrome logging
    def logger(self, front, back, result):
        self._analysis.append({"test": self._tests, "front": front, "back": back, "result": result})

    # getters follow
    @property
    def candidate(self):
        return self._candidate

    @property
    def tests(self):
        return self._tests

    @property
    def isPalindrome(self):
        return self._is_a_palindrome

    @property
    def analysis(self):
        return self._analysis

    if __name__ == "__main__":

    word1 = "a toyota"
    word2 = "python coding"
 
    palindrome = Palindrome(word1)
    palindrome1 = Palindrome(word2)

    print(f"The word {word1} = {palindrome.isPalindrome}")
    print(f"The word {word2} = {palindrome1.isPalindrome}")'''

- [x] **CRUD**
* Stands for Create, Read, Update, and Delete which refers to operations that can be performed on stored data within a database
- [x] **Sort, Search-Linear/Binary**
* Sort: Rearrange data within a list or array based on given parameters
* Search-Linear/Binary: Methods for searching and deriving data from a list. Linear is a sequential search (one by one), while binary finds the middle element until the element is matched with the desired one.