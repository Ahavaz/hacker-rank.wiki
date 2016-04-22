> [[Hacker Rank|Home#hacker-rank-octocat]] ▸ [[30 Days of Code|Home#30-days-of-code]] ▸ **Day 0: Hello, World.**

**Task**  
To complete this challenge, you must save a line of input from stdin to a variable, print `Hello, World.` on a single line, and finally print the value of your variable on a second line.

You've got this!

**Note**: The instructions are Java-based, but we support submissions in many popular languages. You can switch languages using the drop-down menu above your editor.

**Input Format**  
A single line of text denoting *inputString* (the variable whose contents must be printed).

**Output Format**  
Print `Hello, World.` on the first line, and the contents of *inputString* on the second line.

**Sample Input**  
```
Welcome to 30 Days of Code!
```

**Sample Output**  
```
Hello, World. 
Welcome to 30 Days of Code!
```

---

###### Solution

**`Java`**
```java
import java.util.Scanner;

public class Solution {
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		String inputString = in.nextLine();
		in.close();

		System.out.println("Hello, World.");

		System.out.println(inputString);
	}
}
```

===  

**`C#`**
```c#
using System;
using System.Collections.Generic;
using System.IO;

public class Solution {
    static void Main(String[] args) {
        String inputString; // declare a variable to hold our input
        inputString = Console.ReadLine(); // get a line of input from stdin and save it to our variable
        
        // Your first line of output goes here
        Console.WriteLine("Hello, World.");
        
        // Write the second line of output
        Console.WriteLine(inputString);
    }
}
```