# EX 5D Flower Planting.

## DATE:

## AIM:
To write a Java program for given constraints.
You are given n gardens, labelled from 1 to n.
You also have a list called paths, where each element paths[i] = [xi, yi] represents a bidirectional road connecting the garden xi and the garden yi.
You want to plant one flower in each garden, and there are exactly 4 types of flowers labelled as 1, 2, 3, and 4.
Your goal is to plant flowers such that no two connected gardens (i.e., connected via a path) have the same flower type.
Return any valid flower assignment as an array where answer[i] is the flower type planted in the (i+1)th garden.

It is guaranteed that:
No garden is connected to more than 3 other gardens.
A valid flower assignment always exists.

<img width="177" height="292" alt="image" src="https://github.com/user-attachments/assets/36aa40cb-1cdd-4746-b1a6-fc51ce6e96aa" />

## Algorithm
1. Start and read the number of gardens n and paths m.
2. Build an adjacency list to represent which gardens are connected.
3. For each garden, check the flower types already used by its connected neighbors.
4. Assign the smallest available flower type (1–4) that isn’t used by any neighbor.
5. After assigning flowers to all gardens, print the final flower arrangement.

## Program:
```java
Developed by: VINNUSH KUMAR L S
Register Number: 212223230244

import java.util.*;

public class GardenFlowerPlanner {
    public static int[] assignFlowers(int n, int[][] paths) {
        @SuppressWarnings("unchecked")
        List<Integer>[] adj = new ArrayList[n];
        for (int i = 0; i < n; i++) adj[i] = new ArrayList<>();
        for (int[] path : paths) {
            int a = path[0] - 1;
            int b = path[1] - 1;
            adj[a].add(b);
            adj[b].add(a);
        }
        int[] result = new int[n];
        for (int i = 0; i < n; i++) {
            boolean[] used = new boolean[5];
            for (int neighbor : adj[i]) {
                int flower = result[neighbor];
                if (flower != 0) used[flower] = true;
            }
            for (int flower = 1; flower <= 4; flower++) {
                if (!used[flower]) {
                    result[i] = flower;
                    break;
                }
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        int[][] paths = new int[m][2];
        for (int i = 0; i < m; i++) {
            paths[i][0] = sc.nextInt();
            paths[i][1] = sc.nextInt();
        }
        int[] result = assignFlowers(n, paths);
        for (int flower : result) System.out.print(flower + " ");
        System.out.println();
    }
}
```

## Output:
<img width="376" height="442" alt="image" src="https://github.com/user-attachments/assets/a3049eff-4141-4529-9744-c026b867932f" />

## Result:
The program successfully implemented and the expected output is verified.

---

