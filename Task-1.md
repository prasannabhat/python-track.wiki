# The scope of the task is as follows

##Background
Almost all the programs / scripts receive some command line arguments. If the number of arguments are small, then this method is very convenient. But if the options are large , it might be cumbersome to supply all the arguments through command line.  
It becomes easier for the user if there is a flexibility that some of the arguments can come from a file (ex : XML file) and some can be supplied through command line.  
This script should combine them appropriately and prepare the final arguments.

## Problem
Write a module to parse command line arguments and return a Dictionary object with key value corresponding to arguments.  
It should also be possible to supply an xml file which can also supply values to the arguments.
The values given by the command line will have the higher priority if same argument is present both in command line & xml file. Having this option of supplying the arguments through XML file makes it flexible.  

The file usage.txt has the details of command line arguments.  
File config.xml is a sample file which also contains the values for the arguments. 
The argument date-column should always be returned as list even though a single entry is configured. 
To make handling array generic list elements will have XML attribute type="list"
Array argument can not be given as command line argument. (lets restrict that way for now)  
Ex :  
python track.py sync --user python --xml config.xml  
If the mandatory parameters are not present the function should throw an exception.

## Project Structure  
Use branch task_1.
* track.py is the main script file , which will call other library functions. This is part of the bigger project.
* library is python package which contains several modules, one of which is argparser.py , to parse the command line arguments.
* The argparser module has a single interface function parse_args() which by default reads sys.argv to parse.
* This function can also take args argument , mainly for testing purpose so that test data can be provided.
* Few test cases are written in test_argparser.py using unittest module, I will add some more to it.
* These test cases can be run from the root folder using command  
python -m unittest -f  
More details about unittest can be found here  https://docs.python.org/3.4/library/unittest.html 

## Solution Approach 

A part of function parse_args() is already written.  
Some hints
* Use the python's very nice argparse module to parse the command line arguments.  
A very nice tutorial for the same is available here https://docs.python.org/3/howto/argparse.html#id1.  
This also prints a nice help message. It stops in case a mandatory argument is not provided.  
* Find an appropriate XML parsing library to read in the XML file.

Remember : The main scope of the task is to combine with arguments from command line and XML file (if given) and return a dictionary object.

## Clarifications
Eneter any doubts, clarifications , questions here
