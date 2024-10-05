Imagine you have a big stack of index cards, each with a different number written on it. You want to go through each card one by one, read the number, and write it down in a notebook. A for loop is like having a magical helper that automatically takes each card from the stack, reads it, and helps you write it down without you having to do anything extra.

In programming, a for loop does the same thing: it helps you repeat an action for each item in a list, a range of numbers, or any collection of things. It saves you from having to write the same instructions over and over again.

So, if you have a list of numbers and you want to print each one, you use a for loop to go through each number and print it, just like going through each card in your stack.


***

**Level : Easy**

**1. Write a for loop to print numbers from 1 to 10.**

_Solution:_


```
for i in range(0, 21):
    print(i)
```


**2. Use a for loop to print the elements of a list: [2, 4, 6, 8, 10]**

_Solution_

```
a = [2,4,6,8,10]

for i in a:
    print(i)

```

**3. Write a for loop to iterate through the characters of the string "Python"**

```
a = "Python"

for char in a:
    print(char)

```


**4. Write a for loop to print even numbers between 1 and 20**

```
a = range(0,20)

for i in a:
    if i % 2 == 0:
        print(i)

```

**5. Print the numbers 1 to 15, but skip the number 10 using continue**

```

a = range(1,16)

for i in a:
    if i == 10:
        continue
    print(i)

```

**6. Use a for loop to sum all the numbers from 1 to 100.**

```
a = range(1,101)
sum=0

for i in a:
    sum+=i
print(sum)

```




Easy Level (1-36)



Create a list of fruits and use a for loop to print each fruit in uppercase.
Write a for loop to count the number of vowels in the string "data science".
Use a for loop to find the product of all numbers from 1 to 10.
Write a for loop to reverse a string: "hello".
Use a for loop to print only the positive numbers from the list [-5, 3, -1, 9, -7, 8].
Write a for loop to print all the odd numbers between 50 and 100.
Use a for loop to append squares of numbers from 1 to 10 to a new list.
Write a for loop to find the factorial of a given number (e.g., 5).
Iterate over a dictionary and print the key-value pairs.
Use a for loop to calculate the average of a list of numbers.
Write a for loop to generate a multiplication table of 7.
Create a nested for loop to print the multiplication table from 1 to 5.
Write a for loop to print every third number between 0 and 30.
Iterate over a list of tuples and print the sum of each tuple.
Use a for loop to find the minimum value in a list.
Write a for loop to print all the numbers between 1 and 50 divisible by both 3 and 5.
Write a for loop to count the number of words in a given string.
Iterate over a list and print the elements in reverse order.
Use a for loop to merge two lists element-wise: [1, 2, 3] and ['a', 'b', 'c'].
Write a for loop to print the Fibonacci sequence up to 10 terms.
Use a for loop to count the occurrences of the letter "a" in a given string.
Write a for loop to flatten a nested list: [[1, 2], [3, 4], [5, 6]].
Iterate over a list of names and print only those starting with the letter 'A'.
Use a for loop to remove duplicates from a list.
Write a for loop to generate the first 10 triangular numbers.
Write a for loop to concatenate all strings in a list.
Iterate over a string and print only the unique characters.
Use a for loop to print all prime numbers between 1 and 50.
Write a for loop to split a string into words and print each word on a new line.
Use a for loop to print the length of each word in a list.
Intermediate Level (37-72)
Write a for loop to transpose a 2D matrix represented as a list of lists.
Use a nested for loop to generate a pattern of stars (*) with 5 rows.
Write a for loop to calculate the dot product of two lists [1, 2, 3] and [4, 5, 6].
Use a for loop to determine whether a list is sorted in ascending order.
Write a for loop to count the frequency of elements in a list.
Use a for loop to generate a dictionary mapping numbers from 1 to 5 to their squares.
Write a for loop to calculate the sum of the diagonal elements of a 2D square matrix.
Use a for loop to find the intersection of two lists.
Write a for loop to print all palindromes in a list of strings.
Use a for loop to reverse the words in a given sentence.
Write a for loop to implement the bubble sort algorithm.
Use a for loop to find the most frequent character in a string.
Write a for loop to flatten a nested dictionary.
Use a for loop to create a list of cumulative sums of a list of numbers.
Write a for loop to rotate a list by n positions.
Use a for loop to check if two strings are anagrams.
Write a for loop to generate Pascal's triangle up to 5 rows.
Use a for loop to count the number of unique elements in a list.
Write a for loop to implement the insertion sort algorithm.
Use a for loop to check if a string is a pangram.
Write a for loop to group elements of a list based on their parity (even or odd).
Use a for loop to generate all possible pairs of elements from two lists.
Write a for loop to calculate the sum of each row in a 2D matrix.
Use a for loop to find all perfect squares up to 100.
Write a for loop to remove all elements from a list that are present in another list.
Use a for loop to implement Caesar's cipher for a given string.
Write a for loop to count the number of times a substring appears in a given string.
Use a for loop to determine if a list is a palindrome.
Write a for loop to find the longest word in a given sentence.
Use a for loop to create a dictionary with character frequencies in a string.
Write a for loop to generate all possible combinations of a given list.
Use a for loop to split a list into chunks of n elements.
Write a for loop to remove all None values from a list.
Use a for loop to find the second largest number in a list.
Write a for loop to convert a list of strings to a list of integers.
Use a for loop to generate all substrings of a given string.
Advanced Level (73-108)
Write a for loop to implement the selection sort algorithm.
Use a for loop to generate the power set of a given set.
Write a for loop to calculate the Levenshtein distance between two strings.
Use a for loop to simulate rolling two dice and print all possible outcomes.
Write a for loop to merge two sorted lists into a single sorted list.
Use a for loop to generate all permutations of a given list.
Write a for loop to find the longest increasing subsequence in a list.
Use a for loop to implement matrix multiplication for two 2D matrices.
Write a for loop to solve the Tower of Hanoi problem for n disks.
Use a for loop to implement the quicksort algorithm.
Write a for loop to determine if a given number is an Armstrong number.
Use a for loop to calculate the GCD of two numbers using the Euclidean algorithm.
Write a for loop to find all pairs in a list that sum up to a given target.
Use a for loop to generate a spiral matrix of size n x n.
Write a for loop to implement depth-first search (DFS) in a graph.
Use a for loop to convert a number from decimal to binary.
Write a for loop to check if a list contains a cycle.
Use a for loop to generate the Sieve of Eratosthenes for finding prime numbers.
Write a for loop to calculate the determinant of a 2x2 matrix.
Use a for loop to find all narcissistic numbers between 1 and 1000.
Write a for loop to implement the knapsack problem.
Use a for loop to find the median of a list of numbers.
Write a for loop to implement the Dijkstra algorithm for shortest paths.
Use a for loop to generate all possible partitions of a given integer.
Write a for loop to implement a basic text compression algorithm.
Use a for loop to calculate the nth Fibonacci number using matrix exponentiation.
Write a for loop to solve a system of linear equations using Gaussian elimination.
Use a for loop to simulate Conway's Game of Life for n iterations.
Write a for loop to implement a simple chatbot that responds to user input.
Use a for loop to implement the Monte Carlo method for estimating the value of pi.
Write a for loop to solve the 8-queens problem.
Use a for loop to find the longest palindromic substring in a given string.
Write a for loop to implement the Bellman-Ford algorithm for finding shortest paths.
Use a for loop to calculate the rank of a matrix.
Write a for loop to implement the Boyer-Moore majority vote algorithm.
Use a for loop to create a fractal pattern using turtle graphics.
