> [[Hacker Rank|Home#hacker-rank-octocat]] ▸ [[Contests|Home#contests]] ▸ [[Project Euler|Home#project-euler]] ▸ **Multiples of 3 and 5**

**Task**  
If we list all the natural numbers below 10 that are multiples of 3 or 5, we get 3, 5, 6 and 9. The sum of these multiples is 23.

Find the sum of all the multiples of 3 or 5 below *N*.

**Input Format**  
First line contains *T* that denotes the number of test cases. This is followed by *T* lines, each containing an integer, *N*.

**Output Format**  
For each test case, print an integer that denotes the sum of all the multiples of 3 or 5 below *N*.

**Constraints**  
1 ≤ *T* ≤ 10⁵  
1 ≤ *N* ≤ 10⁹

**Sample Input**  
```
2
10
100
```

**Sample Output**  
```
23
2318
```

---

###### Solution

**`Java`**
```java
import java.util.Scanner;

public class Solution {
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		int t = in.nextInt();

		while (t-- > 0) {
			int n = in.nextInt();
			long sum = 0;
			long maxBy3 = (n - 1) / 3;
			long maxBy5 = (n - 1) / 5;
			long maxBy15 = (n - 1) / 15;
			sum += 3 * maxBy3 * (1 + maxBy3) / 2;
			sum += 5 * maxBy5 * (1 + maxBy5) / 2;
			sum -= 15 * maxBy15 * (1 + maxBy15) / 2;
			System.out.println(sum);
		}
		in.close();
	}
}
```
