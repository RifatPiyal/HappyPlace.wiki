1. # Create an object of Math class with constructor method                                          

class Math: #  creating a class                                                            
    def __init__(self):  # object of a class is instantiated with __init__ method                                
        print("This is the constructor method.")  # printing output                                                  

2.# To check whether a given integer is prime or not 

def is_prime(n): # Assumes that n is a positive natural number 


    # We know 1 is not a prime number 
    if n == 1: 
        return False 

    i = 2
    # This will loop from 2 to int(sqrt(x))

    while i*i <= n:
        # Check if i divides x without leaving a remainder
        if n % i == 0:
            # This means that n has a factor in between 2 and sqrt(n)
            # So it is not a prime number
            return False
        i += 1
    # If we did not find any factor in the above loop,
    # then n is a prime number
    return True


3. #Find the maximum number in an array                                               

def largest(arr, n): # in arr[] of size n                                                       
    # Initialize maximum element                                                                
    max = arr[0]                                          

    #  compare every element with current max                                                                                                                                                    
    for i in range(1, n): #  Loop through the array                                                                                                        
        if arr[i] > max:  #  Compare elements of array with max                                                                                          
            max = arr[i]
    return max