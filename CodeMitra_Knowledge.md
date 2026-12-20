# CodeMitra Knowledge Base: C Programming for Beginners

## Variables and data types
A variable is a named box in memory. In C you must declare its type first: int (whole numbers), float or double (decimals), char (one character).
Example:
int age = 18;
float gpa = 8.5;
char grade = 'A';
printf("%d %.1f %c", age, gpa, grade);

## if-else decisions
if-else lets a program choose a path. The condition in brackets is true if it is non-zero.
Example:
if (marks >= 40) printf("Pass");
else printf("Fail");

## Loops
Loops repeat code. Use a for loop when you know how many times to repeat, and a while loop when you repeat until a condition fails.
Example:
for (int i = 1; i <= 5; i++) { printf("%d ", i); }

## Arrays
An array stores many values of the same type in a row. Indexes start at 0, so an array of size 5 has indexes 0 to 4.
Example:
int a[5] = {10, 20, 30, 40, 50};
printf("%d", a[2]); // prints 30

## Strings
A string in C is a char array that ends with the null character '\0'. Use string.h functions like strlen and strcpy.
Example:
char name[] = "Asha";
printf("%s has %d letters", name, strlen(name));

## Functions
A function is a reusable block of code. It can take parameters and return a value.
Example:
int square(int x) { return x * x; }
printf("%d", square(4)); // prints 16

## Pointers
A pointer stores the memory address of another variable. The & operator gives the address, and * reads the value at an address.
Example:
int x = 10;
int *p = &x;
printf("%d", *p); // prints 10
*p = 20; // x is now 20

## Dynamic memory (malloc and free)
malloc asks the heap for memory while the program runs. Always call free() afterwards, or you get a memory leak.
Example:
int *p = malloc(5 * sizeof(int));
if (p == NULL) return 1;
free(p);

## Structures
A struct groups different data types under one name, like a record for a student.
Example:
struct Student { char name[20]; int roll; };
struct Student s = {"Ravi", 7};
printf("%d", s.roll);

## Recursion
Recursion is when a function calls itself. Every recursive function needs a base case to stop.
Example:
int fact(int n) { if (n <= 1) return 1; return n * fact(n - 1); }

# Quiz bank (ask one at a time, never repeat in a session)
1. Q: What is the index of the first element in a C array? Options: A) 0 B) 1 C) -1. Answer: A.
2. Q: Which operator gives the address of a variable? A) * B) & C) #. Answer: B.
3. Q: Which function releases memory taken by malloc? A) delete() B) remove() C) free(). Answer: C.
4. Q: How does a C string end? A) '\n' B) '\0' C) '.'. Answer: B.
5. Q: Which loop is best when you know the number of repeats? A) for B) switch C) goto. Answer: A.
6. Q: A recursive function must have a... A) pointer B) base case C) struct. Answer: B.
7. Q: Which type stores a decimal number? A) int B) char C) float. Answer: C.
8. Q: Which symbol reads the value at a pointer's address? A) & B) * C) %. Answer: B.
9. Q: How many times does for(int i=0;i<3;i++) run? A) 2 B) 3 C) 4. Answer: B.
10. Q: Which keyword sends a value back from a function? A) return B) break C) goto. Answer: A.
