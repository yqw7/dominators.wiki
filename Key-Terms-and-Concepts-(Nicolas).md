
- [x] **Binary/Hexadecimal, Bit, Nibble, Byte**
* Binary: Binary is a base 2 decimal (1s and 0s, on or off) system used and understood by computers
   - Bit: (binary digiit) The smallest unit of data in a computer containing a binary value
   - Nibble: 4-bit or half-byte binary unit used in computer technology 
   - Byte: 8-bit or 2-nibble binary unit used in computer technology 
* Hexadecimal: Hexadecimal is a base 16 decimal system used to represent 4 bits of binary data in a more readable form for humans. (letters + numbers)
![image](https://user-images.githubusercontent.com/89167131/150307461-c91f0328-7773-44a3-b06b-55de4bf47df3.png)
- [x] **Data, Data Abstraction**
* Data: In computing, data is information that is efficient in movement or processing (text, numbers, etc.).
* Data Abstraction: Data abstraction is a process of hiding irrelevant information in order to reduce complexity and focus on relevant information. An example of abstraction is the grouping and translation of bits into information like numbers, characters, and colors.
* EX: Joke API converts JSON data to text to be read and understood by the user
![image](https://user-images.githubusercontent.com/89167131/150308486-f967237b-5d0f-4088-80c6-f16281b28110.png)
- [x] **Lossless/Lossy Compression**
* Lossless: Method of compression that involves no loss of data by "packing" data into a smaller file size.
* Lossy: Method of compression in which the file size is reduced by eliminating certain data from the file.
* EX: Lossy vs. Lossless 
![image](https://user-images.githubusercontent.com/89167131/150490505-fe1dcd27-bcb3-43f1-8bf8-421fdb6bc38f.png)
- [x] **Metadata**
* Metadata is data about data. For example, metadata for a file would be date created, file size, etc. as it is data that provides information about other data.
* EX: Metadata of a PDF:
![image](https://user-images.githubusercontent.com/89167131/150490952-f0182e3b-f825-4597-a6ef-f511738502d7.png)
- [x] **Computer Network, Parallel/Distributed computing**
* Computer Network: Interconnected computing devices that communicate to exchange data between each other.
   - Parallel computing: Computing on a single device of multiple tasks at the same time to increase efficiency
   - Distributed computing: Computing on multiple devices to complete a single task efficiently
* EX: Parallel vs Distributed Computing
![image](https://user-images.githubusercontent.com/89167131/150491519-a6d3e1c9-bef7-489c-9dc7-31aafcb37c6f.png)
- [x] **Protocol, TCP/IP, HTTP, GET, POST**
* Protocol: Used in object-oriented programming that sets rules that allow devices to communicate with one another.
   - TCP/IP: Transmission Control Protocol/Internet Protocol, a set of communication protocols used to connect network devices on the internet. IP addresses act as the route for the exchange of data.
   - HTTP: Hypertext Transfer Protocol is a protocol which allows users to interact with websites through client and server data exchanges.
   - GET: Protocol for a website to request data from a web server
   - POST: Protocol which takes user inputs and sends the data to the server to be used. (opposite of GET)
* EX: API uses GET protocol to extract data from the server
![image](https://user-images.githubusercontent.com/89167131/150304672-4951c8af-c05f-4a70-ae03-5c1095115427.png)
- [x] **Library, Dependencies, Import**
* Library: Collections of prewritten code / functions / procedures that can be used to optimize a task.
   - Dependencies: An essential library for the code to run (piece of code relies on another to run)
   - Import: An import is when you call upon a specific library to extract data from it to be used in your code.
* EX: Imports libraries that are essential for the code to run (requests). Dependencies 
![image](https://user-images.githubusercontent.com/89167131/150302654-48246089-700b-428c-a2b6-7c8b9092d003.png)
- [x] **Web API, REST, FETCH, Async, Request, Response**
* Web API: An API or collection of data that can be accessed through the web using the HTTP protocol
   - REST: Representation State Transfer (RESTful API) A web API which allows for interaction with RESTful web services
   - FETCH: API method used in JavaScript to request from the network and load it into the HTTP website.
   - Async: Asynchronous, data that can be accessed without refreshing the webpage 
   - Request: User input sent to the server as parameters for specific data
   - Response: Using the request output the requested data back to the webpage
* EX: My Web API and Asynch CRUD Database
![image](https://user-images.githubusercontent.com/89167131/150305013-426d5fff-5b35-4835-855e-53e727ec953c.png)
https://www.delp.rocks/nicolas/
![image](https://user-images.githubusercontent.com/89167131/150305225-879730ec-df23-45c9-b7f4-ab3c491925a3.png)
![image](https://user-images.githubusercontent.com/89167131/150304672-4951c8af-c05f-4a70-ae03-5c1095115427.png)
- [x] **Blueprints**
* Blueprints: Tool to organize app routes and name them specifically
![image](https://user-images.githubusercontent.com/89167131/150303596-d68f85ce-25b3-4330-aa51-bd3665aff74b.png)
![image](https://user-images.githubusercontent.com/89167131/150311857-d0005822-a147-48ef-9b24-a62c372ac93d.png)
- [x] **MVC**
* MVC: Model-view-controller, is a software design pattern that separates the user-interface from the data from the application logic.
* EX: MVC
![image](https://user-images.githubusercontent.com/89167131/150492099-53a4779e-e435-4198-bb83-c714edd8ea85.png)
- [x] **Code Sequence, Procedures/Functions, Procedural Abstraction**
* Code Sequence: Basic algorithm where steps are carried out and completed in a specific order to reach a desired goal.
* Procedures/Functions: Block of code that is called to perform a task and return and output as a result
* Procedural Abstraction: Understanding when to use a procedure and what it does but not completely understanding how it does it.
* EX: Login function and temperature converter function
https://www.delp.rocks/login/
![image](https://user-images.githubusercontent.com/89167131/150305867-89f13ded-ca3c-4574-a6ae-40165d815444.png)
https://replit.com/@nicm21/Python-Hello-Series#procedury.py
![image](https://user-images.githubusercontent.com/89167131/150306954-cf4e69bb-69c0-4880-bea6-6a8b9eb96106.png)
- [x] **OOP, Class, Attribute, Method, Object**
* OOP: Object-oriented programming, programming system that relies on classes and objects which can contain data or code.
   - Class: Code template for creating objects in OOP using parameters 
   - Attribute: A property of a class or object that stores data
   - Method: Procedure associated with a message and an object. Defines the behavior of an object.
   - Object: An object consists of methods and attributes that are the units of code for the process.
* EX: Palindrome class that uses parameters
```
import re

class Palindrome:
    palindrome initializer method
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
    print(f"The word {word2} = {palindrome1.isPalindrome}")

```

- [x] **CRUD**
* Stands for Create, Read, Update, and Delete which refers to operations that can be performed on stored data within a database
* EX: CRUD Database
https://www.delp.rocks/crud/
![image](https://user-images.githubusercontent.com/89167131/150306112-47d97239-87d3-4bcf-93dd-978beb86c055.png)
- [x] **Sort, Search-Linear/Binary**
* Sort: Rearrange data within a list or array based on given parameters
* Search-Linear/Binary: Methods for searching and deriving data from a list. Linear is a sequential search (one by one), while binary finds the middle element until the element is matched with the desired one.
EX: Linear vs. Binary Search
![image](https://user-images.githubusercontent.com/89167131/150492699-5bfe2ad8-81e1-4db2-9c64-a4b24f66ae8c.png)