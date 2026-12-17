# EX 5A 0/1 Knapsack Problem - Branch&Bound

## DATE:

## AIM:
To Write a Java program to solve 0/1 Knapsack problem using Branch and Bound Approach.
You are heading a college entrepreneurship cell that can invest in up to N student-startups.

For each startup i you know: cost[i] — the amount (in ₹ lakh) required to join the showcase; profit[i] — the estimated profit (in ₹ lakh) you’ll gain if it succeeds. You have a total budget of B ₹ lakh. Pick a subset of startups so that the sum of costs ≤ B and the sum of profits is maximised.

Because N can be as large as 50, a plain exhaustive search (2^N) is too slow.
The recommended approach is Branch & Bound with a fractional-knapsack upper bound (but any algorithm that meets the constraints is accepted).

Input Format:
N
B
cost[1] cost[2] … cost[N]
profit[1] profit[2] … profit[N]

1 ≤ N ≤ 50
1 ≤ B ≤ 1,000,000
1 ≤ cost[i], profit[i] ≤ 10,000

Output Format:
maxProfit

## Algorithm
1. Start and read the number of startups N, total budget B, and each startup’s cost and profit.
2. Sort the startups in descending order of profit-to-cost ratio to improve bounding efficiency.
3. Define a bound function to compute the upper bound of achievable profit (including fractional profit if budget remains).
4. Use DFS with Branch and Bound. Explore two possibilities for each startup — include it (if within budget) or exclude it. Prune any branch where the upper bound ≤ current best profit.
5. Return the highest profit (best) obtained from feasible startup selections within the budget.

## Program:
```java
Developed by: VINNUSH KUMAR L S
Register Number: 212223230244

import java.util.*;

public class StartupShowcaseOptimizer {
    static int N, B;
    static int[] c, p;
    static int best = 0;

    static double bound(int idx, int cw, int cv) {
        if (cw >= B) return cv;
        double val = cv;
        int rem = B - cw;
        while (idx < N && c[idx] <= rem) {
            rem -= c[idx];
            val += p[idx];
            idx++;
        }
        if (idx < N) val += p[idx] * (rem / (double) c[idx]);
        return val;
    }

    static void dfs(int idx, int cw, int cv) {
        if (idx == N) {
            best = Math.max(best, cv);
            return;
        }
        if (bound(idx, cw, cv) <= best) return;
        if (cw + c[idx] <= B)
            dfs(idx + 1, cw + c[idx], cv + p[idx]);
        dfs(idx + 1, cw, cv);
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        N = sc.nextInt();
        B = sc.nextInt();
        int[] cost = new int[N];
        int[] prof = new int[N];
        for (int i = 0; i < N; i++) cost[i] = sc.nextInt();
        for (int i = 0; i < N; i++) prof[i] = sc.nextInt();
        sc.close();

        Integer[] idx = new Integer[N];
        Arrays.setAll(idx, i -> i);
        Arrays.sort(idx, Comparator.comparingDouble(i -> -(double) prof[i] / cost[i]));
        c = new int[N];
        p = new int[N];
        for (int i = 0; i < N; i++) {
            c[i] = cost[idx[i]];
            p[i] = prof[idx[i]];
        }
        dfs(0, 0, 0);
        System.out.println(best);
    }
}
```

## Output:
<img width="328" height="208" alt="image" src="https://github.com/user-attachments/assets/e2b69770-db78-47bd-b494-21c1d2fb752e" />

## Result:
The program successfully solved 0/1 Knapsack problem using branch & bound and output is verified.

---

# EX 5B Topological Sort - Khan's Algorithm

## DATE:

## AIM:
To write a Java program for given constraints.
Problem Description:
A software development team is preparing for a product release. The release consists of multiple tasks, each dependent on other tasks being completed first. Determine a valid order in which all tasks can be completed. If it is not possible due to cyclic dependencies, output that the release cannot be scheduled.

Each task is labeled from 0 to n-1. The dependencies are provided in the form of pairs [a, b] which means task a depends on task b.
Implement a program to find a valid task execution order using topological sort.

Input Format:
An integer n — number of tasks.
An integer m — number of dependencies.
m lines follow with two integers a and b — representing a depends on b.

Output Format:
If a valid order exists, print the task numbers in a possible execution order (space-separated).
If not, print "Release cannot be scheduled".

<img width="341" height="363" alt="image" src="https://github.com/user-attachments/assets/f0355541-4f66-49da-bcd3-171a799a7c1f" />

## Algorithm
1. Start and read the number of tasks n and dependency pairs.
2. Build a directed graph using an adjacency list and compute the indegree of each node.
3. Add all nodes with indegree = 0 (no dependencies) to a queue.
4. While the queue is not empty, remove a task and add it to the task order. Decrease the indegree of its dependent tasks; if any reaches 0, add it to the queue.
5. If all tasks are processed, print the task order; otherwise, print “Release cannot be scheduled.”

## Program:
```java
Developed by: VINNUSH KUMAR L S
Register Number: 212223230244

import java.util.*;

public class prog {
    public static List<Integer> findTaskOrder(int n, int[][] dependencies) {
        List<Integer> order = new ArrayList<>();
        List<List<Integer>> graph = new ArrayList<>();
        int[] indegree = new int[n];
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] dep : dependencies) {
            graph.get(dep[1]).add(dep[0]);
            indegree[dep[0]]++;
        }
        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < n; i++) {
            if (indegree[i] == 0) q.offer(i);
        }
        while (!q.isEmpty()) {
            int curr = q.poll();
            order.add(curr);
            for (int neighbor : graph.get(curr)) {
                indegree[neighbor]--;
                if (indegree[neighbor] == 0) q.offer(neighbor);
            }
        }
        if (order.size() != n) return null;
        return order;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        int[][] dependencies = new int[m][2];
        for (int i = 0; i < m; i++) {
            dependencies[i][0] = sc.nextInt();
            dependencies[i][1] = sc.nextInt();
        }
        List<Integer> result = findTaskOrder(n, dependencies);
        if (result == null) {
            System.out.println("Release cannot be scheduled");
        } else {
            for (int task : result) System.out.print(task + " ");
        }
    }
}
```

## Output:
<img width="685" height="505" alt="image" src="https://github.com/user-attachments/assets/46d10218-1c7c-4711-a8e5-f04a077ca40d" />

## Result:
The program successfully implemented and the expected output is verified.

---

# EX 5C Graph coloring

## DATE:

## AIM:
To write a Java program for given constraints.
Problem Description:
In a hilly region, several radio towers are installed to provide communication services. Due to signal interference, two adjacent towers (i.e., in communication range of each other) must not use the same frequency channel.
You are given N radio towers and their communication ranges represented as an undirected graph. Assign channels (colors) to these towers using at most M channels such that no two adjacent towers use the same channel.

Input Format:
First line contains two integers: N (number of towers), and M (number of available frequency channels).
Next line contains an integer E — number of edges representing the communication range.
Next E lines contain two integers u and v — representing that tower u and tower v are within range (0-based index).

Output Format:
Print "YES" if it is possible to assign frequencies to towers such that no two adjacent towers have the same frequency. Otherwise, print "NO".

<img width="182" height="440" alt="image" src="https://github.com/user-attachments/assets/b32078a2-c79d-4a25-88c4-e51144b5456f" />

## Algorithm
1. Start and read the number of nodes n, available colors m, and edges e.
2. Construct an adjacency list to represent the graph connections.
3. Assign colors to each node one by one using recursion.
4. Before coloring a node, check if assigning the current color is safe (no adjacent node has the same color).
5. If all nodes can be safely colored, print “YES”; otherwise, print “NO.”

## Program:
```java
Developed by: VINNUSH KUMAR L S
Register Number: 212223230244

import java.util.*;

public class prog {
    public static boolean isColorable(List<List<Integer>> graph, int[] color, int node, int m, int n) {
        if (node == n) return true;
        for (int c = 1; c <= m; c++) {
            if (isSafe(graph, color, node, c)) {
                color[node] = c;
                if (isColorable(graph, color, node + 1, m, n)) return true;
                color[node] = 0;
            }
        }
        return false;
    }

    public static boolean isSafe(List<List<Integer>> graph, int[] color, int node, int c) {
        for (int neighbor : graph.get(node)) {
            if (color[neighbor] == c) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        int e = sc.nextInt();
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int i = 0; i < e; i++) {
            int u = sc.nextInt();
            int v = sc.nextInt();
            graph.get(u).add(v);
            graph.get(v).add(u);
        }
        int[] color = new int[n];
        if (isColorable(graph, color, 0, m, n))
            System.out.println("YES");
        else
            System.out.println("NO");
        sc.close();
    }
}
```

## Output:
<img width="328" height="480" alt="image" src="https://github.com/user-attachments/assets/16b8b54d-cd45-4f2b-83d4-7404b3880ae2" />

## Result:
The program successfully implemented and the expected output is verified.

---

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

# EX 5E Minimum Spanning Tree - Boruvka's Algorithm

## DATE:

## AIM:
To write a Java program for given constraints.
Boruvka's Algorithm - Minimum Spanning Tree
Find the MST using Boruvka's Algorithm for a weighted undirected graph.

<img width="292" height="235" alt="image" src="https://github.com/user-attachments/assets/06246b27-37a9-40a8-bd7a-37a1d5187cd1" />

## Algorithm
1. Start and read the number of vertices V and edges E of the graph.
2. Initialize each vertex as a separate component (Disjoint Set / Union-Find).
3. For every component, find its cheapest outgoing edge connecting it to another component.
4. Add all such cheapest edges to the MST and merge (union) the connected components.
5. Repeat until all vertices belong to a single component, then print the total MST weight.

## Program:
```java
Developed by: VINNUSH KUMAR L S
Register Number: 212223230244

import java.util.*;

public class BoruvkaMST {
    static int[] parent;

    static int find(int i) {
        if (parent[i] != i)
            parent[i] = find(parent[i]);
        return parent[i];
    }

    static void union(int x, int y) {
        parent[find(x)] = find(y);
    }

    static int boruvkaMST(int V, List<Edge> edges) {
        parent = new int[V];
        for (int i = 0; i < V; i++) parent[i] = i;
        int components = V;
        int mstWeight = 0;

        while (components > 1) {
            Edge[] cheapest = new Edge[V];
            for (Edge e : edges) {
                int set1 = find(e.src), set2 = find(e.dest);
                if (set1 == set2) continue;
                if (cheapest[set1] == null || cheapest[set1].weight > e.weight)
                    cheapest[set1] = e;
                if (cheapest[set2] == null || cheapest[set2].weight > e.weight)
                    cheapest[set2] = e;
            }
            for (int i = 0; i < V; i++) {
                Edge e = cheapest[i];
                if (e != null && find(e.src) != find(e.dest)) {
                    mstWeight += e.weight;
                    union(e.src, e.dest);
                    components--;
                    System.out.println("Edge: " + e.src + "-" + e.dest + " Weight: " + e.weight);
                }
            }
        }
        return mstWeight;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int V = sc.nextInt();
        int E = sc.nextInt();
        List<Edge> edges = new ArrayList<>();
        for (int i = 0; i < E; i++) {
            edges.add(new Edge(sc.nextInt(), sc.nextInt(), sc.nextInt()));
        }
        int totalWeight = boruvkaMST(V, edges);
        System.out.println("Total Weight of MST: " + totalWeight);
        sc.close();
    }
}

class Edge {
    int src, dest, weight;
    Edge(int s, int d, int w) {
        src = s;
        dest = d;
        weight = w;
    }
}
```

## Output:
<img width="624" height="470" alt="image" src="https://github.com/user-attachments/assets/7f428f33-8068-4a89-98a6-6be1f413cc92" />

## Result:
The program successfully implemented and the expected output is verified.
