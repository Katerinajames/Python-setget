
 # Time Class

A simple Python class for representing and managing time (hours, minutes, and seconds).

## Description

The `Time` class allows you to create a time object and get or set its hour, minute, and second values using getter and setter methods.

## Features

- Initialize a time with hour, minute, and second
- Get the current hour, minute, or second
- Set a new hour, minute, or second

## Usage

```python
from time_class import Time  # or just paste the class in your file

# Create a Time object
p = Time(1, 2, 3)

# Get values
print(p.gethour())    # Output: 1
print(p.getminute())  # Output: 2
print(p.getsecond())  # Output: 3

# Set new values
p.sethour(10)
p.setminute(45)
p.setsecond(30)

print(p.gethour())    # Output: 10
print(p.getminute())  # Output: 45
print(p.getsecond())  # Output: 30
Class Methods
Method              	Description
__init__(h, m, s)  	Creates a new Time object
sethour(h)         	Sets the hour
gethour()          	Returns the hour
setminute(m)	       Sets the minute
getminute()	        Returns the minute
setsecond(s)	       Sets the second
getsecond()	        Returns the second
Notes

    No validation is currently performed (e.g., hour can be > 23, minutes/seconds > 59).
    This is a basic implementation intended for learning purposes.

Author

Created as a simple example of a Python class with getters and setters.

 
 
 
 
 
