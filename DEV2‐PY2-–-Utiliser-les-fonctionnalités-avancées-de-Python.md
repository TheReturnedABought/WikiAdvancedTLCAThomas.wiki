1. Décorateurs (PY2-1)
A decorator modifies a function’s behavior without changing its core implementation.
Here’s an example:

python
Copy code
# Define a decorator that logs the execution time of a function
import time

def timing_decorator(func):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(f"{func.__name__} executed in {end_time - start_time:.4f} seconds")
        return result
    return wrapper

@timing_decorator
def slow_function():
    time.sleep(2)  # Simulate a long process
    print("Function completed!")

# Call the decorated function
slow_function()
Output:

javascript
Copy code
Function completed!  
slow_function executed in 2.0001 seconds
Explanation:

The timing_decorator calculates and prints how long the function takes to execute.
The @timing_decorator syntax wraps the slow_function with this behavior.
2. Générateurs (PY2-2)
Generators are used to create iterables without storing the entire sequence in memory.

python
Copy code
# A generator to yield even numbers up to n
def even_numbers(n):
    for i in range(n):
        if i % 2 == 0:
            yield i  # Yield values one by one

# Use the generator
for num in even_numbers(10):
    print(num)
Output:

Copy code
0
2
4
6
8
Explanation:

The yield keyword generates values on demand, saving memory compared to returning a full list.
3. Fonctions Lambda (PY2-3)
Lambda functions provide concise, anonymous functions.

python
Copy code
# Use lambda to sort a list of dictionaries by age
people = [{"name": "Alice", "age": 25}, {"name": "Bob", "age": 20}, {"name": "Eve", "age": 30}]

# Sort by 'age' using lambda
sorted_people = sorted(people, key=lambda person: person['age'])

print(sorted_people)
Output:

python
Copy code
[{'name': 'Bob', 'age': 20}, {'name': 'Alice', 'age': 25}, {'name': 'Eve', 'age': 30}]
Explanation:

The lambda function extracts the 'age' key for sorting.
4. Filtres et Maps (PY2-4)
Use filter() and map() for efficient data manipulation.

python
Copy code
numbers = [1, 2, 3, 4, 5, 6]

# Filter out even numbers
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))

# Square each number using map
squared_numbers = list(map(lambda x: x**2, numbers))

print("Even numbers:", even_numbers)
print("Squared numbers:", squared_numbers)
Output:

less
Copy code
Even numbers: [2, 4, 6]
Squared numbers: [1, 4, 9, 16, 25, 36]
5. Expressions Régulières (PY2-5)
Regular expressions are powerful for text processing.

python
Copy code
import re

# Sample text
text = "My email is example@example.com and my phone is +1234567890."

# Extract email and phone number
email = re.search(r'\S+@\S+', text)
phone = re.search(r'\+\d+', text)

print("Email:", email.group())
print("Phone:", phone.group())
Output:

makefile
Copy code
Email: example@example.com  
Phone: +1234567890
Explanation:

The re.search() function uses regular expressions to extract patterns.