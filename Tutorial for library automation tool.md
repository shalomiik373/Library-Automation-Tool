## INTRODUCTION
The Library Automation System tool is a command line interface and it has been created in Python in order to automate simple operations of a library. The system stores a collection of books and the functionalities which the user may access include adding new records of books, showing all the existing book records, searching a book, issuing a book which is available and returning a previously issued book. The system stores its data in a JSON file so as to preserve its data after the program is terminated. This project is a good example of using Python to implement modular programming, utilize data structures like lists and dictionaries, and work with files, including JSON file types. Database Management System, instead, it uses Python modules for managing data that makes it an easy project.

##SYSTEM ARCHITECTURE AND DATA STORAGE
# The program divides its functionality into three main concerns: user interface, application logic, and data persistence. User interface is shown by a simple text menu on the command line, which collects input and displays output of operations. Application logic is split into different functions, implementing particular library features. Data persistence is based on the file library_data.json, in which library data is stored in JSON format. By isolating concerns, functions perform specific tasks and share a common catalog of book entries throughout a program run.
# When started the program imports two standard library Python modules, json and os. The JSON library enables us to store Python structures in JSON format and load JSON data as Python structures. The cycle of the two operations is referred to as serialization/deserialization. The OS module provides an interface to the Operating System functionality, in particular the one that determines whether a storage file exists. Also, a constant DB_FILE, is there which holds the string value librarydata.json, so the location of the storage file is easy to change if ever needed.

import json
import os
DB_FILE = "library_data.json"

## FILE READING AND WRITING OPERATIONS
Two functions, read_library_file() and write_library_file(), handle the data persistence of the application. The function read_library_file() loads the saved book data when the program starts, by checking whether the data file exists through the function os.path.exists(DB_FILE). It firstly invokes the function os.path.exists(DB_FILE) to check if the json file is present in the current directory. If so, the file is opened with the Python open() function in the reading mode, with the returned file object assigned to f_obj. The json.load() method then converts the file content from json format back into a python list of dictionaries, which is returned to where read_library_file() is called and saved as the active catalog for the application. If the file does not exist, an empty list is returned instead so the application does not require the existence of a saved data file and can start with a new empty catalog.

def read_library_file():
    if os.path.exists(DB_FILE):
        with open(DB_FILE, "r") as f_obj:
            return json.load(f_obj)
    return []
    
By contrast, the function write_library_file(catalog) is designed to save changes made to the catalog. Given the current catalog as an argument, the function opens the JSON file in write mode and uses the json.dump() function to convert the Python list and dictionaries into JSON and write them to file. The indent=4 argument is passed to prettify the JSON output by indenting it four spaces, which helps with manual inspection of the file. This function is called whenever a book is added to the catalog or borrowed/returned, thereby updating the stored information, and allowing for persistence, rather than just existing as temporary data in RAM.
def write_library_file(catalog):
    with open(DB_FILE, "w") as f_obj:
        json.dump(catalog, f_obj, indent=4)
        
## BOOK REGISTRATION AND CATALOG MANAGEMENT
New book registration functionality is realized through the add_new_entry(catalog) function, that takes in a catalog as a parameter. It leverages Python's input() function to collect a new book title and an author name from a user. Then it forms a new dictionary of these values, together with an availability property initialized to True, and inserts it in the catalog using the append() method of the list. Once the record has been inserted, it invokes write_library_file(catalog), that stores an updated list into a JSON file. A message is printed to signify that the registration operation has ended successfully. This functionality illustrates a usage of dictionaries as containers of property name-value pairs, and of a list as a mutable collection of entries to which new elements are appended.

def add_new_entry(catalog):
    user_title = input("Enter book title: ")
    writer = input("Enter author name: ")
    entry = {
        "title": user_title,
        "author": writer,
        "available": True
    }
    catalog.append(entry)
    write_library_file(catalog)
    print("Book added successfully!")

The purpose of the function show_all_entries(catalog) is to get and print all the book entries that exist in the catalog at the moment. Prior to starting the iteration over the list, the function checks if the catalog is empty or not. An empty list is regarded as False by Python and hence it can easily tell if there aren't any entries to show. In such a case a message is printed and the function immediately ends with a return command. Otherwise a for loop and the enumerate() function are used to loop over all dictionaries inside the catalog. The enumerate() function is useful to get an index for every record and the parameter start=1 is set in order to start showing the count from one (not zero). Inside the loop the book title, the name of the author and availability status are stored in separate variables and then used for print commands. A conditional statement is used to change the value of the boolean variable availability to a more human-friendly expression, either 'Available' or 'Borrowed'. The formatted strings are finally used to output all these values with consistent formatting.

def show_all_entries(catalog):
    if not catalog:
        print("No books found.")
        return

    print("\n--- Library Books ---")
    for idx, item in enumerate(catalog, start=1):
        avail_status = "Available" if item["available"] else "Borrowed"
        print(f"{idx}. {item['title']} | "
              f"{item['author']} | {avail_status}")

## BOOK SEARCH FUNCTIONALITY
The application provides a function for finding books through find_entry(catalog). It allows finding a book by its title without a full title match being required. Upon invocation, the function prompts the user for a search string which it converts to lowercase with the lower() method call. A boolean variable called is_found is defined and set to False, to be used as a flag indicating whether or not an entry has been found. The function cycles through each of the dictionaries in the catalog comparing the user entered search string to a lower case rendition of the book title using the lower() method once again. Utilizing the in operator for string searches, the code checks if the string provided by the user exists somewhere in the title string, enabling searches for segments of titles to be performed, as well as being a case-insensitive search (e.g. The search string "harry" would find "Harry Potter and the Sorcerer's Stone"). On finding a match it outputs the title, author and available information and sets is_found to True. After the loop is finished it checks is_found and outputs an error message if it is False.

def find_entry(catalog):
    query_title = input("Enter book title to search: ").lower()
    is_found = False
    for item in catalog:
        if query_title in item["title"].lower():
            print("\nBook Found!")
            print("Title:", item["title"])
            print("Author:", item["author"])
            print("Available:", item["available"])
            is_found = True
    if not is_found:
        print("Book not found.")

## BOOK BORROWING AND AVAILABILITY MANAGEMENT
The function checkout_entry(catalog) encapsulates the borrowing functionality, changing the availability of a book to borrowed. It takes an input from a user that specifies a title to check out, makes the input lower case for matching purposes, and loops over all titles in the catalog comparing the input title with the titles stored in the catalog. Unlike the search function which allows substring matching by using the in operator, the borrowing function is more restrictive by requiring a full match of titles after making both titles lowercase. When a title in the catalog is matched to the input title, it is checked whether the book is currently available or not through an if statement evaluating the available attribute in that record, and if it is available (True), it gets set to False meaning the book is now checked out. Then, write_library_file(catalog) is called to save changes, and a success message is printed. If the book is already checked out (False), the borrowing function will indicate that to the user and not proceed. The return statement is called once a title in the catalog is matched, so as not to continue looping after a successful (or unsuccessfully, if borrowed) match, and if no title in the catalog matches, a message is printed informing that the title to be borrowed doesn't exist in the catalog.

def checkout_entry(catalog):
    query_title = input("Enter book title to borrow: ").lower()
    for item in catalog:
        if item["title"].lower() == query_title:
            if item["available"]:
                item["available"] = False
                write_library_file(catalog)
                print("Book borrowed successfully!")
            else:
                print("Sorry, this book is already borrowed.")
            return
    print("Book not found.")

The function checkout_entry(catalog) encapsulates the borrowing functionality, changing the availability of a book to borrowed. It takes an input from a user that specifies a title to check out, makes the input lower case for matching purposes, and loops over all titles in the catalog comparing the input title with the titles stored in the catalog. Unlike the search function which allows substring matching by using the in operator, the borrowing function is more restrictive by requiring a full match of titles after making both titles lowercase. When a title in the catalog is matched to the input title, it is checked whether the book is currently available or not through an if statement evaluating the available attribute in that record, and if it is available (True), it gets set to False meaning the book is now checked out. Then, write_library_file(catalog) is called to save changes, and a success message is printed. If the book is already checked out (False), the borrowing function will indicate that to the user and not proceed. The return statement is called once a title in the catalog is matched, so as not to continue looping after a successful (or unsuccessfully, if borrowed) match, and if no title in the catalog matches, a message is printed informing that the title to be borrowed doesn't exist in the catalog.

def checkin_entry(catalog):
    query_title = input("Enter book title to return: ").lower()
    for item in catalog:
        if item["title"].lower() == query_title:
            if not item["available"]:
                item["available"] = True
                write_library_file(catalog)
                print("Book returned successfully!")
            else:
                print("This book was not borrowed.")
            return
    print("Book not found.")

## MAIN MENU AND PROGRAM CONTROL FLOW
The primary execution control of the program is contained within run_menu(), the function that handles interactions between the user and the application and drives the program. When the function first runs, it calls read_library_file() to load the saved library from file. A list returned by the read_library_file() function is assigned to catalog and passed to other functions called from run_menu(). Inside run_menu(), there is a while True loop that displays a menu, reads input and processes commands. While in this loop the user is allowed to use more than one feature without quitting the program.
  Six options of application functions are listed in menu and these options are prompted by user. Then based on input menu option an if-elif-else structure drives program flow. A function call to add_new_entry() is used for the case when the user wishes to add a new book, show_all_entries() for printing the catalog and find_entry() is called for title searching. The next two options call respectively checkout_entry() and checkin_entry(), with each of those receiving catalog list in their parameters. The last option ends the execution and breaks the loop after printing an ending message. Invalid input to menu will trigger an else branch which prints message, then loop restarts.

def run_menu():
    catalog = read_library_file()
    while True:
        print("\n========== LIBRARY AUTOMATION SYSTEM ==========")
        print("1. Add Book")
        print("2. Display Books")
        print("3. Search Book")
        print("4. Borrow Book")
        print("5. Return Book")
        print("6. Exit")
        user_sel = input("\nEnter your choice (1-6): ")
        if user_sel == "1":
            add_new_entry(catalog)
        elif user_sel == "2":
            show_all_entries(catalog)
        elif user_sel == "3":
            find_entry(catalog)
        elif user_sel == "4":
            checkout_entry(catalog)
        elif user_sel == "5":
            checkin_entry(catalog)
        elif user_sel == "6":
            print("Thank you for using the Library System!")
            break
        else:
            print("Invalid choice. Please try again.")

## PROGRAM ENTRY POINT
Lastly in the source file, the application contains a Python standard convention: if name == "main":, then call run_menu(). This is a python idiomatic way to separate running a script versus importing it as a module. When a Python file is executed directly, the interpreter sets the special variable _name_ to be "main", thus the if-statement is true and calls the function that executes the program's main menu. But if the python file is imported in another, the statement won't be true since name will have the module's _name_ in it, hence won't run the function, allowing for more flexible use of the program functions without invoking its user interface inadvertently.

if __name__ == "__main__":
    run_menu()

## IMPLEMENTATION CONSIDERATIONS AND POTENTIAL IMPROVEMENTS
Now, the application offers a minimal level of functionality needed for managing a library. Should the system be taken beyond its basic level of development, consideration must be given to some of its limitations. For instance, there is currently no validation of inputs and a user may save a new book record without providing an author name and/or a book title. In this instance, using string methods such as strip() would be helpful to validate the input before creating the record. A further potential issue is that new books can be saved as records even if they are duplicates, as the code does not presently check if a book with the entered title and author already exists as a record in the system. Also, because the borrowing and returning of books are handled using only the titles, problems might occur if more than one book in the collection has the same title. If a unique ID was allocated to each record, this would alleviate such an issue.
  A further consideration is how to handle the errors that may occur during file access. The current version assumes the JSON file has valid data and that permission is given to read and write that file. An error may occur and raise an exception that halts the program's run in the case of file corruption, or if access to the file is denied. The use of try-except blocks could therefore be incorporated to handle possible exceptions such as json.JSONDecodeError and PermissionError. Also, saving the data in JSON files works for a small scale app but when the records increase it gets inefficient. Since the entire catalogue is written every time an update is made, using a database like SQLite would be preferable for bigger catalogues or if the app's requirements grow. Enhancements might include deleting books, registering new members, tracking the history of books borrowed by a member, implementing a due date feature, adding an advanced search function and designing a GUI.

## CONCLUSION
Using standard Python libraries, this tutorial shows how you can build a basic data management application - in this case, a library automation system. This combines related modular functions and data, held as a dictionary in lists, and a boolean, to create an organized, small application for managing a set of records. You can create modular functions for tasks such as: register new books, display all books, search for a book, borrow a book and return a book. You can demonstrate an application of several fundamental Python constructs - including: functions, modularity, conditionals, loops, dictionaries and lists - alongside two useful concepts in programming: file persistence, implemented via JSON serialization, and modular design. While there's minimal input validation, no duplicate checking, limited error handling, and poor scalability, the structured application design makes this project easy to extend.
