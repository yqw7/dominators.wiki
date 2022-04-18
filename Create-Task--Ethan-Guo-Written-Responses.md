**A**  
The purpose of the program is to perform a number of tasks based on a menu on a given user-inputted list. In the video, I used the list 3, 2, 6, 7, 837, 9, 28, 3, 2. Then, I did the sum, average and mode of the list. To do that, I just have to input the corresponding number to the function. For example, the mode function was used by inputting the number 4. The input of the program was both the inputting of the beginning list of numbers and the input of what function that the user wanted to do. The output shows up right under the menu as a number.   

**B**  
1.   
data_list = input("Input a number list: ")    
data_list = data_list.split(" ")   
data_list = list(map(int, data_list))
2.   
def mode1():  
  max_count = -1   
  max_num = 0  
  for index in range(len(data_list)):  
    if data_list.count(data_list[index]) > max_count:   
      max_count = data_list.count(data_list[index])  
      max_num = data_list[index]  
  return max_num   

The list being used above is called data_list. It holds the list that the user has inputted when the program first runs. This means that the values in the list are all integers that the user has inputted. My program relies on this list. Without this list and then there would be no way to store the user inputted data. Trying to store the values inputted into individual variables would be unreasonable. Plus a lot of functions would not work if the the data was stored in a variable instead of a list. It would be impossible to perform any functions on the list without too much complexity.   

**C**   
1.   
def sum(data):  
  return sum(data)  
2.   
print(sum(data_list))   

The identified procedure just finds the sum of the data given. The function is defined and created with the parameter data. The built-in Python function called sum() is then used to. The function returns the sum() of data. 

**D**   
1.   
def list_menu():   
  print()    
  title = "List Functions" + banner   
  buildmenu(title, list_func)     
  
2.   
def buildmenu(banner, options):    
  print(banner)   
      
   
  functions = {}   
  functions[0] = ["Exit"]    
  for op in options:    
    index = len(functions)     
    functions[index] = op      
     
     
    
       
  for key, value in functions.items():    
    print(key, '->', value[0])    
    
     
  choice = input("What function would you like: ")     
     
  try: #try converting to integer    
    #convert to number      
    choice = int(choice)   
    if choice == 0: #exit choice, stop loop      
      return        #return means leave function    
    try:  #try to run as playground function     
      action = functions.get(choice)[1]    
      exec(open(action).read())    
    except:     
      try:  #try to run as function    
        action()   
      except:   
        print(f"Bad action: {action}")   
      #end function try  
    #end playground try   
  except ValueError: #not a number error   
    print(f"Not a number: {choice}")   
  except: #traps all other errors   
    print(f"Invalid choice: {choice}")      
 
  buildmenu(banner, options)   
  #end validation try      

The Second function is the buildmenu() function. It creates a menu using whatever list of functions and banner you put it in. It also contains the same code that allows you to choose whatever option you want. It take whatever you choose, and picks the corresponding value in a list of functions. It then tries to execute whatever it pulled out as a file and if that doesn't work, then it runs it as a function. This same buildmenu() function is used to make the submenus. Instead of having two functions for creating a main menu and a submenu, I just run buildmenu() with a different list of functions for the submenu. 