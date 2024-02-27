# Section A
## State of System
The Address Book Application is a working user generated console application. The starter data is available by default.
## Classes
* Address Entry - is a data class that stores an Address Entry for the application. Holds methods to change any of its data variables and a comparator for sorting
* Address Book - container class that is in charge of holding a LinkedList of Address Entries. This class also introduces more methods to organize and represent the data. Find(String) is O(n) function that searches for a unique set of values. remove(String) utilizes find to remove data and is approximately O(n + n). The list() function displays the contents of the current Address Book at O(n). The add function inserts an entry of Address Entry into Address Book's list O(n).
* Menu Class - Menu contains additional functionalities that extend from AddressBook. loadFile(String) tries to read in a user's file 
# Section B
![UMLAddressBookApp](https://github.com/GeoCort/AddressBook/assets/93002810/036539d8-4eeb-457b-b242-1c786f6b2e25)
