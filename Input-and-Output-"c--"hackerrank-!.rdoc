# Input and Output 
## Objective
In this challenge, we practice reading input from stdin and printing output to stdout.

In C++, you can read a single whitespace-separated token of input using cin, and print output to stdout using cout. For example, let's say we declare the following variables:

string s;
int n;

and we want to use cin to read the input "High 5" from stdin. We can do this with the following code:

cin >> s >> n;

This reads the first word ("High") from stdin and saves it as string _s_ , then reads the second word ("_5_") from stdin and saves it as integer _n_.

If we want to print these values to stdout, separated by a space, we write the following code:
`cout << s << " " << n << endl;
`
This code prints the contents of string _s_ , a single space (_" "_), then the integer_i_ . We end our line of output with a newline using endl. This results in the following output:

`High 5`

## Task
Read _3_ numbers from stdin and print their sum to stdout.

## Input Format

One line that contains
space-separated _3_ integers: _a_ ,_b_ ,and _c_ .
## Constraints
### 1 <= a, b, c <= 1000 .

## Output Format

Print the sum of the three numbers on a single line.

## Sample Input

1 2 7

## Sample Output

10

## Explanation

The sum of the three numbers is 1+2+7 = 10 .

## code :
`

* #include <cmath>
* #include <cstdio>
* #include <vector>
* #include <iostream>
* #include <algorithm>
* using namespace std;


* int main() {
*     /* Enter your code here. Read input from STDIN. Print output to STDOUT */   
*     int a , b , c ;
*     cin >> a >> b >> c ;
*     int sum = a+b+c;
*     cout << sum << endl;
*     return 0;
* }

***


`





