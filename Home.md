# Welcome to the genericdatabase wiki!

Here I will tell you of what genericdatabase is all about.

The short summary is \:

With this library I want to be able to store hierarchical connected key-value-pairs of the most common used datatypes in a database.

My use-cases are logging and data exchange between different threads and different applications.

Currently my database scheme follows this idea \:

* it consists of 3 tables \: DBEntry, DBData and DBString
* DBEntry holds 2 lists with references to DBData and DBString 
* DBData and DBString store key-value-pairs with int-int and int-String
* int will most likely be replaced by long to be able to store database Id values
* DBEntry has a timestamp
* DBData and DBString implement a datatype coded as long, which is represented by an enum to be human readable

