# CSCI124-CH03-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH03PE02 Instructions  
Consider the given program in which the statements are in the incorrect order.

Rearrange the statements so that the program prompts the user to input the height and the radius of the base of a cylinder and outputs the volume and surface area of that cylinder.

> Format the output to two decimal places.  
### CH03PE02 Test  
**Input:**  
3.5  
1.5  
**Output:**  
Volume of the cylinder = 24.74  
Surface area: 47.12  
## CH03PE04 Instructions  
During each summer, John and Jessica grow vegetables in their backyard and buy seeds and fertilizer from a local nursery. The nursery carries different types of vegetable fertilizers in various bag sizes. 

When buying a particular fertilizer, they want to know the price of the fertilizer per pound and the cost of fertilizing per square foot. 

The following program prompts the user to enter the size of the fertilizer bag, in pounds, the cost of the bag, and the area, in square feet, that can be covered by the bag. 

The program should output the desired result. However, the program contains logic errors. Find and correct the logic errors so that the program works properly.

```cpp
//Logic errors.
#include <iostream>
#include <iomanip>

using namespace std;

int main()
{  
    double cost;
    double area;
    double bagSize;
    
    cout << fixed << showpoint << setprecision(2);
    
    cout << "Enter the amount of fertilizer, in pounds, "
         << "in one bag: ";
    cin >> bagSize;
    cout << endl;
    
    cout << "Enter the cost of the " << bagSize
         << " pound fertilizer bag: ";
    cin >> cost;
    cout << endl;
    
    cout << "Enter the area, in square feet, that can be "
         << "fertilized by one bag: ";
    cin >> area;
    cout << endl;
    
    cout << "The cost of the fertilizer per pound is: $"
         << bagSize / cost << endl;
    
    cout << "The cost of fertilizing per square foot is: $"
         << area / cost << endl;
    return 0;
}
```
>Format your output with `setprecision(2)` to ensure the proper number of decimals for testing!
### CH03PE04 Test  
**Input:**  
50  
44.99  
5000  
**Output:**  
The cost of the fertilizer per pound is: $0.90  
The cost of fertilizing per square foot is: $0.01  
## CH03PE06 Instructions  
Write a program that accepts as input the mass, in grams, and density, in grams per cubic centimeters, and outputs the volume of the object using the formula: *volume = mass / density*. 

Format your output to two decimal places.
### CH03PE06 Test  
**Input:**  
425.50  
1.216   
**Output:**  
The volume of the object is: 349.92   
## CH03PE10 Instructions
Paula and Danny want to plant evergreen trees along the back side of their yard. They do not want to have an excessive number of trees. 

Write a program that prompts the user to input the following: 
1. The length of the yard. 
2. The radius of a fully grown tree. *(Use **3.14159** as the constant value for any calculations that may need pi)*.
3. The required space between fully grown trees. 

The program outputs:
1. The number of trees that can be planted  along the back side of their yard.
2. The total space that will be occupied by the fully grown trees.

>Format your output with `setprecision(2)` to ensure the proper number of decimals for testing!
### CH03PE10 Test  
**Input:**  
400  
2.5  
1   
**Output:**  
The number of trees that can be planted: 66  
Total area occupied by the trees: 1295.91  