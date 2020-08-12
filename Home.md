# WELCOME to the PERSONAL PASSWORD MANAGER Wiki!

### INTRODUCTION
I certainly know how difficult it is to remember all my web accounts, especially when using **strong** passwords. To try to recall this information is frustrating, especially when you need this information now! As a last resort, you enevitably reset or recreate a new strong password. By the time you need to use it again, you forget this new password. So, this viscious cycle begins again. Ugh!

![password manager](https://user-images.githubusercontent.com/25227237/86290525-90276200-bbbb-11ea-959d-e2b50f8f53b5.jpg)

### WHOAMI
Hi I'm **Benjamin Watson** (Ben), a Cyber Security Engineer and budding programmer.

### OUTCOME - Solution expected to achieve
The purpose of this project is to create an application that will allow a user to store passwords on their personal computer. The Personal Password Manager Application allows the user to save a web address, a username, and a password for an unlimited number of entries _(upper limit defined by available capacity)_. The user will have the ability to retrieve all entries, create new entries, and delete specific entries.

### SOFTWARE - What it does
Setup SW:  
* create Database, if required.
* tests db connectivity and print
* builds table and rows  

Main Block:
* handles Administrator Authentication
* establishes Database/Table connections  
* builds Welcome screen and user options menu
* calls modular functions based on user entry
* quits application  

Modules:  
* creates new Table entries in password vault, _new_pwd.py_
* view all passwords, _searchall.py_
* delete select accounts, _delete.py_