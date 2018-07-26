```
def sort_array(source_array):
    # Return a sorted array.
    arr = []
    dict_even = dict()
    if len(source_array) != 0: 
        for mark, value in enumerate(source_array):
            if value % 2 != 0:
                arr.append(value)
                arr = sorted(arr)
            else:
                dict_even[mark] = value
        for key,value in dict_even.items():
            arr.insert(key,value)
                
        return arr
    else:
        return source_array
```