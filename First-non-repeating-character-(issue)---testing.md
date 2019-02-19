#### Write a function named first_non_repeating_letter that takes a string input, and returns the first character that is not repeated anywhere in the string.

#### For example, if given the input 'stress', the function should return 't', since the letter t only occurs once in the string, and occurs first in the string.

#### As an added challenge, upper- and lowercase letters are considered the same character, but the function should return the correct case for the initial letter. For example, the input 'sTreSS' should return 'T'.

#### If a string contains all repeating characters, it should return an empty string ("") or None -- see sample tests.

### This is my solution for the question 

def first_non_repeating_letter(string):
    
### if string is empty return "empty string
    if string == '':
        return ''

### create a dictionary  to count how manny times letter is in the string  
    ds = {}
    
    for letter in string:
        if letter in ds:
            ds[letter] += 1
        else:
            ds[letter] = 1

### gets the minimum value form the "dict"  
    if min(ds.values()) > 1:
        return ''
    
    return [i for i in ds if ds[i] == 1 ][0]


### The problem is , that the result in my IDE is exactly how is should be (works perfect)
### but when testing it gives me a random answers every time. 