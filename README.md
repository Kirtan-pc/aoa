# Recursion Tree

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter n, a, b and k: ");

        int n = sc.nextInt();
        int a = sc.nextInt();
        int b = sc.nextInt();
        int k = sc.nextInt();

        int nodes = 1;
        int size = n;
        int level = 0;
        double total = 0;

        System.out.println("\nRecursion Tree:");

        while (size > 1) {

            double work = nodes * Math.pow(size, k);

            System.out.println("Level " + level +
                    ": Nodes = " + nodes +
                    ", Size = " + size +
                    ", Work = " + work);

            total = total + work;

            nodes = nodes * a;
            size = size / b;
            level++;
        }

        System.out.println("Leaf Level " + level +
                ": Nodes = " + nodes);

        total = total + nodes;

        System.out.println("Total Cost = " + total);
    }
}

# Master Theorem


import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a, b and k: ");

        int a = sc.nextInt();
        int b = sc.nextInt();
        int k = sc.nextInt();

        double p = Math.log(a) / Math.log(b);

        System.out.println("\nValue of log base b of a = " + p);

        if (p > k) {

            System.out.println("Case 1: a dominates");
            System.out.println("Time Complexity = O(n^" + p + ")");

        }
        else if (p == k) {

            System.out.println("Case 2: Both are equal");
            System.out.println("Time Complexity = O(n^" + k + " log n)");

        }
        else {

            System.out.println("Case 3: n^k dominates");
            System.out.println("Time Complexity = O(n^" + k + ")");
        }
    }
}

#B-tree Insertion

import java.util.Scanner;

class BTreeNode {

    int[] keys = new int[3];
    BTreeNode[] child = new BTreeNode[4];

    int n = 0;
    boolean leaf = true;
}

class BTree {

    BTreeNode root = new BTreeNode();

    void insert(int key) {

        BTreeNode r = root;

        if (r.n == 3) {

            BTreeNode s = new BTreeNode();
            s.leaf = false;
            s.child[0] = r;

            splitChild(s, 0);

            root = s;
        }

        insertNonFull(root, key);
    }

    void insertNonFull(BTreeNode x, int key) {

        int i = x.n - 1;

        if (x.leaf) {

            while (i >= 0 && key < x.keys[i]) {
                x.keys[i + 1] = x.keys[i];
                i--;
            }

            x.keys[i + 1] = key;
            x.n++;
        }

        else {

            while (i >= 0 && key < x.keys[i]) {
                i--;
            }

            i++;

            if (x.child[i].n == 3) {

                splitChild(x, i);

                if (key > x.keys[i]) {
                    i++;
                }
            }

            insertNonFull(x.child[i], key);
        }
    }

    void splitChild(BTreeNode x, int i) {

        BTreeNode y = x.child[i];
        BTreeNode z = new BTreeNode();

        z.leaf = y.leaf;
        z.n = 1;

        z.keys[0] = y.keys[2];

        if (!y.leaf) {
            z.child[0] = y.child[2];
            z.child[1] = y.child[3];
        }

        y.n = 1;

        for (int j = x.n; j >= i + 1; j--) {
            x.child[j + 1] = x.child[j];
        }

        x.child[i + 1] = z;

        for (int j = x.n - 1; j >= i; j--) {
            x.keys[j + 1] = x.keys[j];
        }

        x.keys[i] = y.keys[1];
        x.n++;
    }

    // Display B-Tree level by level

    void display(BTreeNode x, int level) {

        System.out.print("Level " + level + ": ");

        for (int i = 0; i < x.n; i++) {
            System.out.print(x.keys[i] + " ");
        }

        System.out.println();

        if (!x.leaf) {

            for (int i = 0; i <= x.n; i++) {
                display(x.child[i], level + 1);
            }
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BTree tree = new BTree();

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {

            int key = sc.nextInt();
            tree.insert(key);
        }

        System.out.println("\nB-Tree Structure:");

        tree.display(tree.root, 0);
    }
}

# B+ tree Insertion


import java.util.Scanner;

class Node {

    int[] keys = new int[3];
    Node[] child = new Node[4];

    int n = 0;
    boolean leaf = true;
    Node next;
}

class BPlusTree {

    Node root = new Node();

    class Split {
        int key;
        Node right;

        Split(int key, Node right) {
            this.key = key;
            this.right = right;
        }
    }

    void insert(int key) {

        Split s = insertRec(root, key);

        if (s != null) {

            Node newRoot = new Node();
            newRoot.leaf = false;

            newRoot.keys[0] = s.key;
            newRoot.child[0] = root;
            newRoot.child[1] = s.right;
            newRoot.n = 1;

            root = newRoot;
        }
    }

    Split insertRec(Node x, int key) {

        int i;

        if (x.leaf) {

            i = x.n - 1;

            while (i >= 0 && key < x.keys[i]) {
                x.keys[i + 1] = x.keys[i];
                i--;
            }

            if (i >= 0 && key == x.keys[i]) {
                return null;
            }

            x.keys[i + 1] = key;
            x.n++;

            if (x.n <= 2) {
                return null;
            }

            Node z = new Node();
            z.n = 2;

            z.keys[0] = x.keys[1];
            z.keys[1] = x.keys[2];

            x.n = 1;

            z.next = x.next;
            x.next = z;

            return new Split(z.keys[0], z);
        }

        i = 0;

        while (i < x.n && key >= x.keys[i]) {
            i++;
        }

        Split s = insertRec(x.child[i], key);

        if (s == null) {
            return null;
        }

        for (int j = x.n; j > i; j--) {
            x.keys[j] = x.keys[j - 1];
            x.child[j + 1] = x.child[j];
        }

        x.keys[i] = s.key;
        x.child[i + 1] = s.right;
        x.n++;

        if (x.n <= 2) {
            return null;
        }

        Node z = new Node();
        z.leaf = false;
        z.n = 1;

        z.keys[0] = x.keys[2];

        z.child[0] = x.child[2];
        z.child[1] = x.child[3];

        int middle = x.keys[1];

        x.n = 1;

        return new Split(middle, z);
    }

    void display(Node x, int level) {

        System.out.print("Level " + level + ": ");

        for (int i = 0; i < x.n; i++) {
            System.out.print(x.keys[i] + " ");
        }

        System.out.println();

        if (!x.leaf) {

            for (int i = 0; i <= x.n; i++) {
                display(x.child[i], level + 1);
            }
        }
    }

    void displayLeaves() {

        Node x = root;

        while (!x.leaf) {
            x = x.child[0];
        }

        System.out.print("Leaf Nodes: ");

        while (x != null) {

            System.out.print("[");

            for (int i = 0; i < x.n; i++) {
                System.out.print(x.keys[i] + " ");
            }

            System.out.print("] -> ");

            x = x.next;
        }

        System.out.println("NULL");
    }
}

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BPlusTree tree = new BPlusTree();

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {
            tree.insert(sc.nextInt());
        }

        System.out.println("\nB+ Tree Structure:");

        tree.display(tree.root, 0);

        tree.displayLeaves();
    }
}

# Binary Search

public class BinarySearch {
    static void main(String[] args) {
        int a[] = {1,2,3,4,5,6,7,8,9};
        int s = 0;
        int e = a.length-1;
        int t = 8;
        System.out.println("Binary Search");
        System.out.println("array: {1,2,3,4,5,6,7,8,9} ");
        System.out.println("Target = 8");
        int i = BS(a,s,e,t);
        if(i==-1){
            System.out.println("element not found");
        }else{
            System.out.println("Element Found at index: "+ i );
        }


    }

    static int BS(int[] a, int s, int e, int t){
        if(s>e) {
            return -1;
        }
            int m = s + (e - s) / 2;

            if (a[m] < t) {
                return BS(a, m+1, e,t);
            } else if (a[m] > t) {
                return BS(a, s, m-1,t);

            } else {
                return m;
            }

    }
}

# Merge Sort
public class MergeSort {
    static void main(String[] args) {
        int a[] = {1,5,3,4,2};
        System.out.println("before sorting: ");
        for(int i: a){
            System.out.println(i+ " ");
        }
        mergeSort(a, 0, a.length-1);

        System.out.println("After sorting: ");
        for(int i: a){
            System.out.println(i+ " ");
        }


    }

    private static void mergeSort(int[] a, int l, int r) {
        if(l<r){
            int m = (l+r)/2;
            mergeSort(a,l,m);
            mergeSort(a,m+1,r);
            merge(a,l,m,r);
        }
    }

    private static void merge(int[] a, int l, int m, int r) {

        int n1 = m - l+1;  //0 indexed
        int n2 = r-m;
        int la[] = new int[n1];
        int ra[] = new int[n2];

        for (int x = 0; x <n1 ; x++) {
            la[x] = a[x+l];
        }
        for (int x = 0; x <n2 ; x++) {
            ra[x] = a[m+1+x];
        }

        int i = 0;
        int j = 0;
        int k = l;

        while(i<n1 && j<n2){
            if(la[i]<=ra[j]){
                a[k] = la[i];
                i++;
            }else{
                a[k] = ra[j];
                j++;
            }
            k++;
        }
        while(i<n1){
            a[k] = la[i];
            i++;
            k++;
        }
        while(j<n2){
            a[k] = ra[j];
            j++;
            k++;
        }
    }
}


# QuickSort
public class QuickSort {
    static void main(String[] args) {
        int a[] = {2,5,1,4,3};
        System.out.println("before sorting: ");
        for(int n: a){
            System.out.println(n+" ");
        }

        qs(a, 0, a.length-1);
        System.out.println("after sorting: ");
        for(int n: a){
            System.out.println(n+" ");
        }
    }

    private static void qs(int[] a, int s, int e) {
        if(s<e){
            int p = partition(a,s,e);

            qs(a,s,p-1);
            qs(a,p+1,e);
        }
    }

    private static int partition(int[] a, int s, int e) {
        int p = a[s];
        int i = s+1;
        int j = e;

        while(true){
            while(i<=e && a[i]<=p){
                i++;
            }
            while(j>s && a[j]>p){
                j--;
            }
            if(i>=j){
                break;
            }
            int t = a[i];
            a[i] = a[j];
            a[j] = t;
        }
        int t = a[s];
        a[s] = a[j];
        a[j] = t;

        return j;
    }
}

# Fractional Knapsack
import java.sql.SQLOutput;

public class FractionalKnapsack {
    static void main(String[] args) {
        int[] weights = {20, 40, 60};
        int[] profits = {60,100,80};
        int capacity = 50;
        int n = weights.length;
        //table creation and adding data
        double[][] items = new double[n][3];
        for(int i = 0; i<n;i++){
            items[i][0] = weights[i];
            items[i][1] = profits[i];
            items[i][2] = (double)profits[i]/weights[i];

        }

        //sorting into descending order of p/w ratio
        for(int i = 0; i<n-1;i++){
            for(int j = i+1; j < n;j++ ){
                if(items[i][2]<items[j][2]){
                    double[] t = items[i];
                    items[i] = items[j];
                    items[j] = t;
                }
            }
        }
        double totalProfit = 0;
        //selecting items
        for(int i = 0; i<n;i++){
            if(items[i][0]<=capacity){
                totalProfit += items[i][1];
                capacity -= items[i][0];
            }else{
                totalProfit = items[i][2]*capacity;
                break;

            }
        }
        System.out.println("Maximum Profti: "+ totalProfit);


    }
}

# Job Sequencing with Deadlines

public class JobSequencing {

    public static void main(String[] args) {

        char[] job = {'A', 'B', 'C', 'D', 'E'};
        int[] deadline = {2, 1, 2, 1, 3};
        int[] profit = {100, 50, 10, 20, 30};

        int n = job.length;

        // Sort jobs according to profit (descending order)
        for (int i = 0; i < n - 1; i++) {

            for (int j = i + 1; j < n; j++) {

                if (profit[i] < profit[j]) {

                    int temp = profit[i];
                    profit[i] = profit[j];
                    profit[j] = temp;

                    temp = deadline[i];
                    deadline[i] = deadline[j];
                    deadline[j] = temp;

                    char t = job[i];
                    job[i] = job[j];
                    job[j] = t;
                }
            }
        }

        // Find maximum deadline
        int maxDeadline = 0;

        for (int i = 0; i < n; i++) {

            if (deadline[i] > maxDeadline) {
                maxDeadline = deadline[i];
            }
        }

        // Create time slots
        char[] slots = new char[maxDeadline];

        int totalProfit = 0;

        // Schedule jobs
        for (int i = 0; i < n; i++) {

            for (int j = deadline[i] - 1; j >= 0; j--) {

                if (slots[j] == '\0') {

                    slots[j] = job[i];
                    totalProfit += profit[i];

                    break;
                }
            }
        }

        // Display scheduled jobs
        System.out.print("Scheduled Jobs: ");

        for (int i = 0; i < maxDeadline; i++) {

            if (slots[i] != '\0') {
                System.out.print(slots[i] + " ");
            }
        }

        System.out.println("\nMaximum Profit = " + totalProfit);
    }
}

# 0/1 Knapsack Problem


public class Main {

    public static void main(String[] args) {

        int[] weight = {10, 20, 30};
        int[] profit = {60, 100, 120};

        int capacity = 50;
        int n = weight.length;

        int[][] dp = new int[n + 1][capacity + 1];

        // Fill the DP table
        for (int i = 1; i <= n; i++) {

            for (int w = 1; w <= capacity; w++) {

                if (weight[i - 1] <= w) {

                    dp[i][w] = Math.max(
                        profit[i - 1] + dp[i - 1][w - weight[i - 1]],
                        dp[i - 1][w]
                    );
                }

                else {

                    dp[i][w] = dp[i - 1][w];
                }
            }
        }

        System.out.println("Maximum Profit = " + dp[n][capacity]);
    }
}


# LCS


public class Main {

    public static void main(String[] args) {

        String s1 = "ABCDGH";
        String s2 = "AEDFHR";

        int m = s1.length();
        int n = s2.length();

        int[][] dp = new int[m + 1][n + 1];

        // Fill the DP table
        for (int i = 1; i <= m; i++) {

            for (int j = 1; j <= n; j++) {

                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {

                    dp[i][j] = 1 + dp[i - 1][j - 1];
                }

                else {

                    dp[i][j] = Math.max(
                        dp[i - 1][j],
                        dp[i][j - 1]
                    );
                }
            }
        }

        System.out.println("Length of LCS = " + dp[m][n]);

        // Find the LCS string
        String lcs = "";
        int i = m;
        int j = n;

        while (i > 0 && j > 0) {

            if (s1.charAt(i - 1) == s2.charAt(j - 1)) {

                lcs = s1.charAt(i - 1) + lcs;

                i--;
                j--;
            }

            else if (dp[i - 1][j] > dp[i][j - 1]) {

                i--;
            }

            else {

                j--;
            }
        }

        System.out.println("Longest Common Subsequence = " + lcs);
    }
}


# Experiment

Experiment 1: Recurrence Relations using Recursion Tree Method
1. Aim
To implement and analyse recurrence relations using the Recursion Tree Method.
2. Theory
The Recursion Tree Method is used to calculate the time complexity of recursive algorithms.

It represents recursive calls in the form of a tree.
- Each level represents recursive calls.
- The work done at each level is calculated.
- The total cost is the sum of work done at all levels.
For example:
\[
T(n)=2T(n/2)+n
\]

Here:
- 2 = Number of recursive calls.
- n/2 = Size of each subproblem.
- n = Work done at each level.
3. Algorithm
1. Start.
2. Read the values of n, a, b and k.
3. Initialize the number of nodes as 1.
4. Calculate the work at each level.
5. Divide the problem size by b.
6. Multiply the number of nodes by a.
7. Repeat until the problem size becomes 1.
8. Calculate the total cost.
9. Display the result.
10. Stop.
4. Java Code

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter n, a, b and k: ");

        int n = sc.nextInt();
        int a = sc.nextInt();
        int b = sc.nextInt();
        int k = sc.nextInt();

        int nodes = 1;
        int size = n;
        int level = 0;
        double total = 0;

        System.out.println("\nRecursion Tree:");

        while (size > 1) {

            double work = nodes * Math.pow(size, k);

            System.out.println("Level " + level +
                    ": Nodes = " + nodes +
                    ", Size = " + size +
                    ", Work = " + work);

            total = total + work;

            nodes = nodes * a;
            size = size / b;
            level++;
        }

        System.out.println("Leaf Level " + level +
                ": Nodes = " + nodes);

        total = total + nodes;

        System.out.println("Total Cost = " + total);
    }
}



5. Sample Output
Input:
16 2 2 1


Output:
Recursion Tree:
Level 0: Nodes = 1, Size = 16, Work = 16.0
Level 1: Nodes = 2, Size = 8, Work = 16.0
Level 2: Nodes = 4, Size = 4, Work = 16.0
Level 3: Nodes = 8, Size = 2, Work = 16.0
Leaf Level 4: Nodes = 16
Total Cost = 80.0


6. Complexity
- Time Complexity: O(n) for this simulation because the number of iterations depends on the number of recursion levels, which is O(log n), and each iteration performs constant work. More precisely, it is O(log n).
- Space Complexity: O(1), because only a fixed number of variables are used.
7. Inference
The Recursion Tree Method helps calculate the total cost of a recursive algorithm by adding the work done at every level of the recursion tree.
8. Conclusion
Thus, the recurrence relation was successfully analysed using the Recursion Tree Method.

Experiment 2: Recurrence Relations using Master Method
1. Aim
To implement and analyse recurrence relations using the Master Method.
2. Theory
The Master Method is used to find the time complexity of recurrence relations of the form:
\[
T(n)=aT(n/b)+O(n^k)
\]

Where:
- a = Number of recursive calls.
- b = Factor by which the input size is divided.
- \(n^k\) = Work done outside recursive calls.
We calculate:
\[
p=\log_b a
\]

Then compare p with k.

There are three cases:
Condition	Time Complexity
p > k	O(n^p)
p = k	O(n^k log n)
p < k	O(n^k)

3. Algorithm
1. Start.
2. Read values of a, b and k.
3. Calculate p = log(a) / log(b).
4. Compare p with k.
5. If p is greater than k, print O(n^p).
6. If p equals k, print O(n^k log n).
7. Otherwise, print O(n^k).
8. Stop.
4. Java Code

public class Main {

    public static void main(String[] args) {

        int a = 2;
        int b = 2;
        int k = 1;

        double p = Math.log(a) / Math.log(b);

        System.out.println("p = " + p);

        if (p > k) {

            System.out.println("Time Complexity = O(n^" + p + ")");
        }

        else if (Math.abs(p - k) < 0.0001) {

            System.out.println("Time Complexity = O(n^" + k + " log n)");
        }

        else {

            System.out.println("Time Complexity = O(n^" + k + ")");
        }
    }
}



5. Sample Output
p = 1.0
Time Complexity = O(n^1 log n)


6. Complexity
- Time Complexity: O(1), because only a fixed number of mathematical calculations and comparisons are performed.
- Space Complexity: O(1), because only a few variables are used.
7. Inference
The Master Method determines the time complexity of recurrence relations by comparing the number of recursive calls with the work performed outside the recursive calls.
8. Conclusion
Thus, the recurrence relation was successfully analysed using the Master Method.

Experiment 3: Implementation of B-Tree
1. Aim
To implement insertion in a B-Tree.
2. Theory
A B-Tree is a self-balancing tree data structure used to store sorted data.

It is commonly used in databases and file systems.

Important properties:
- A node can contain multiple keys.
- Keys are stored in sorted order.
- A node can have multiple children.
- All leaf nodes are at the same level.
- When a node becomes full, it is split to maintain balance.
In our implementation, we use a minimum degree of 2:
- Maximum keys per node = 3.
- Maximum children per node = 4.
3. Algorithm
1. Start.
2. Create an empty B-Tree.
3. Read the number of elements.
4. Insert each element into the tree.
5. If the root is full, split it and create a new root.
6. Find the correct position for the new key.
7. If a child is full, split that child.
8. Insert the key into the appropriate node.
9. Display the B-Tree level by level.
10. Stop.
4. Java Code

import java.util.Scanner;

class BTreeNode {

    int[] keys = new int[3];
    BTreeNode[] child = new BTreeNode[4];

    int n = 0;
    boolean leaf = true;
}

class BTree {

    BTreeNode root = new BTreeNode();

    void insert(int key) {

        BTreeNode r = root;

        if (r.n == 3) {

            BTreeNode s = new BTreeNode();
            s.leaf = false;
            s.child[0] = r;

            splitChild(s, 0);

            root = s;
        }

        insertNonFull(root, key);
    }

    void insertNonFull(BTreeNode x, int key) {

        int i = x.n - 1;

        if (x.leaf) {

            while (i >= 0 && key < x.keys[i]) {
                x.keys[i + 1] = x.keys[i];
                i--;
            }

            x.keys[i + 1] = key;
            x.n++;
        }

        else {

            while (i >= 0 && key < x.keys[i]) {
                i--;
            }

            i++;

            if (x.child[i].n == 3) {

                splitChild(x, i);

                if (key > x.keys[i]) {
                    i++;
                }
            }

            insertNonFull(x.child[i], key);
        }
    }

    void splitChild(BTreeNode x, int i) {

        BTreeNode y = x.child[i];
        BTreeNode z = new BTreeNode();

        z.leaf = y.leaf;
        z.n = 1;

        z.keys[0] = y.keys[2];

        if (!y.leaf) {
            z.child[0] = y.child[2];
            z.child[1] = y.child[3];
        }

        y.n = 1;

        for (int j = x.n; j >= i + 1; j--) {
            x.child[j + 1] = x.child[j];
        }

        x.child[i + 1] = z;

        for (int j = x.n - 1; j >= i; j--) {
            x.keys[j + 1] = x.keys[j];
        }

        x.keys[i] = y.keys[1];
        x.n++;
    }

    void display(BTreeNode x, int level) {

        System.out.print("Level " + level + ": ");

        for (int i = 0; i < x.n; i++) {
            System.out.print(x.keys[i] + " ");
        }

        System.out.println();

        if (!x.leaf) {

            for (int i = 0; i <= x.n; i++) {
                display(x.child[i], level + 1);
            }
        }
    }
}

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BTree tree = new BTree();

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {

            int key = sc.nextInt();
            tree.insert(key);
        }

        System.out.println("\nB-Tree Structure:");

        tree.display(tree.root, 0);
    }
}



5. Sample Output
Input:
5
2 23 12 32 1


Output:
B-Tree Structure:
Level 0: 12
Level 1: 1 2
Level 1: 23 32


6. Complexity
Let n be the number of keys.
- Insertion Time Complexity: O(log n) per insertion in a balanced B-Tree.
- Space Complexity: O(n) for storing all the keys and tree nodes.
7. Inference
A B-Tree maintains sorted data and remains balanced by splitting full nodes during insertion.
8. Conclusion
Thus, insertion in a B-Tree was successfully implemented and its balanced structure was displayed.


Experiment 4: Implementation of B+ Tree
1. Aim
To implement insertion in a B+ Tree.
2. Theory
A B+ Tree is a self-balancing tree used in databases and file systems.

It is similar to a B-Tree, but there is one important difference:
- In a B-Tree, actual data keys can be stored in internal and leaf nodes.
- In a B+ Tree, all actual data keys are stored in leaf nodes.
- Internal nodes store keys only for searching.
- Leaf nodes are connected using linked pointers, making sequential access easier.
3. Algorithm
1. Start.
2. Create an empty B+ Tree.
3. Read the elements.
4. Insert each element into the appropriate leaf node.
5. If a leaf node becomes full, split it into two nodes.
6. Copy the first key of the new right node into the parent.
7. If an internal node becomes full, split it and promote the middle key.
8. Display the tree level by level.
9. Display the linked leaf nodes.
10. Stop.
4. Java Code
This is an order-3 B+ Tree implementation. Each node can have a maximum of 2 keys.

import java.util.Scanner;

class Node {

    int[] keys = new int[3];
    Node[] child = new Node[4];

    int n = 0;
    boolean leaf = true;
    Node next;
}

class Split {

    int key;
    Node right;

    Split(int key, Node right) {
        this.key = key;
        this.right = right;
    }
}

class BPlusTree {

    Node root = new Node();

    Split insert(Node x, int key) {

        int i;

        if (x.leaf) {

            int[] temp = new int[3];

            for (i = 0; i < x.n; i++) {
                temp[i] = x.keys[i];
            }

            i = x.n - 1;

            while (i >= 0 && temp[i] > key) {
                temp[i + 1] = temp[i];
                i--;
            }

            temp[i + 1] = key;

            if (x.n < 2) {

                x.n++;

                for (i = 0; i < x.n; i++) {
                    x.keys[i] = temp[i];
                }

                return null;
            }

            Node right = new Node();

            x.n = 1;
            x.keys[0] = temp[0];

            right.n = 2;
            right.keys[0] = temp[1];
            right.keys[1] = temp[2];

            right.next = x.next;
            x.next = right;

            return new Split(right.keys[0], right);
        }

        else {

            i = 0;

            while (i < x.n && key >= x.keys[i]) {
                i++;
            }

            Split s = insert(x.child[i], key);

            if (s == null) {
                return null;
            }

            int[] tempKeys = new int[3];
            Node[] tempChild = new Node[4];

            for (int j = 0; j < x.n; j++) {
                tempKeys[j] = x.keys[j];
            }

            for (int j = 0; j <= x.n; j++) {
                tempChild[j] = x.child[j];
            }

            for (int j = x.n; j > i; j--) {
                tempKeys[j] = tempKeys[j - 1];
            }

            for (int j = x.n + 1; j > i + 1; j--) {
                tempChild[j] = tempChild[j - 1];
            }

            tempKeys[i] = s.key;
            tempChild[i + 1] = s.right;

            if (x.n < 2) {

                x.n++;

                for (int j = 0; j < x.n; j++) {
                    x.keys[j] = tempKeys[j];
                }

                for (int j = 0; j <= x.n; j++) {
                    x.child[j] = tempChild[j];
                }

                return null;
            }

            Node right = new Node();
            right.leaf = false;

            x.n = 1;
            x.keys[0] = tempKeys[0];
            x.child[0] = tempChild[0];
            x.child[1] = tempChild[1];

            right.n = 1;
            right.keys[0] = tempKeys[2];
            right.child[0] = tempChild[2];
            right.child[1] = tempChild[3];

            return new Split(tempKeys[1], right);
        }
    }

    void insert(int key) {

        Split s = insert(root, key);

        if (s != null) {

            Node newRoot = new Node();

            newRoot.leaf = false;
            newRoot.keys[0] = s.key;
            newRoot.child[0] = root;
            newRoot.child[1] = s.right;
            newRoot.n = 1;

            root = newRoot;
        }
    }

    void display(Node x, int level) {

        System.out.print("Level " + level + ": ");

        for (int i = 0; i < x.n; i++) {
            System.out.print(x.keys[i] + " ");
        }

        System.out.println();

        if (!x.leaf) {

            for (int i = 0; i <= x.n; i++) {
                display(x.child[i], level + 1);
            }
        }
    }

    void displayLeaves() {

        Node x = root;

        while (!x.leaf) {
            x = x.child[0];
        }

        System.out.print("Leaf Nodes: ");

        while (x != null) {

            System.out.print("[ ");

            for (int i = 0; i < x.n; i++) {
                System.out.print(x.keys[i] + " ");
            }

            System.out.print("] -> ");

            x = x.next;
        }

        System.out.println("NULL");
    }
}

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BPlusTree tree = new BPlusTree();

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {
            tree.insert(sc.nextInt());
        }

        System.out.println("\nB+ Tree Structure:");
        tree.display(tree.root, 0);

        tree.displayLeaves();
    }
}



5. Sample Output
Input:
5
10 20 5 6 12


Output:
B+ Tree Structure:
Level 0: 10
Level 1: 5 6
Level 1: 10 12 20
Leaf Nodes: [ 5 6 ] -> [ 10 12 20 ] -> NULL


Note: This is the expected structure for this order-3 implementation.
6. Complexity
- Insertion Time Complexity: O(log n) per insertion in a balanced B+ Tree.
- Space Complexity: O(n) for storing all keys and nodes.
7. Inference
A B+ Tree maintains sorted data and balance by splitting full nodes. Its linked leaf nodes make sequential searching efficient.
8. Conclusion
Thus, insertion in a B+ Tree was successfully implemented and its structure was displayed.

Experiment 5: Binary Search Algorithm
1. Aim
To implement Binary Search for searching an element in a sorted array.
2. Theory
Binary Search is a searching technique that repeatedly divides a sorted array into two halves.

It compares the middle element with the element to be searched.
- If both are equal, the element is found.
- If the search element is greater, search the right half.
- If the search element is smaller, search the left half.
Important: Binary Search works only on a sorted array.
3. Algorithm
1. Start.
2. Read the number of elements and sorted array.
3. Read the element to be searched.
4. Initialize low = 0 and high = n - 1.
5. Calculate the middle index.
6. If the middle element equals the search element, display its position.
7. If the search element is greater, update low = mid + 1.
8. Otherwise, update high = mid - 1.
9. Repeat until the element is found or low becomes greater than high.
10. Stop.
4. Java Code

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter sorted elements:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        System.out.print("Enter element to search: ");
        int key = sc.nextInt();

        int low = 0;
        int high = n - 1;
        int found = -1;

        while (low <= high) {

            int mid = (low + high) / 2;

            if (arr[mid] == key) {
                found = mid;
                break;
            }

            else if (arr[mid] < key) {
                low = mid + 1;
            }

            else {
                high = mid - 1;
            }
        }

        if (found != -1) {
            System.out.println("Element found at position: " + (found + 1));
        }

        else {
            System.out.println("Element not found");
        }
    }
}



5. Sample Output
Enter number of elements: 5
Enter sorted elements:
10 20 30 40 50
Enter element to search: 30
Element found at position: 3


6. Complexity
Case	Time Complexity
Best Case	O(1)
Average Case	O(log n)
Worst Case	O(log n)

- Space Complexity: O(1), because the iterative implementation uses only a fixed number of extra variables.
7. Inference
Binary Search reduces the search space by half in every iteration, making it faster than Linear Search for sorted arrays.
8. Conclusion
Thus, Binary Search was successfully implemented to search an element in a sorted array.

Experiment 6: Merge Sort
1. Aim
To implement Merge Sort using the Divide and Conquer technique.
2. Theory
Merge Sort is a sorting algorithm based on the Divide and Conquer technique.

It works in three steps:
1. Divide: Divide the array into two halves.
2. Conquer: Recursively sort both halves.
3. Combine: Merge the sorted halves into one sorted array.
Merge Sort continues dividing the array until each part contains only one element.

Then it merges the smaller sorted parts to form the final sorted array.
3. Algorithm
1. Start.
2. Read the number of elements and array.
3. Call the mergeSort() function.
4. Find the middle index of the array.
5. Divide the array into two halves.
6. Recursively sort the left half.
7. Recursively sort the right half.
8. Merge both sorted halves using the merge() function.
9. Display the sorted array.
10. Stop.
4. Java Code

import java.util.Scanner;

public class Main {

    static void mergeSort(int[] arr, int low, int high) {

        if (low < high) {

            int mid = (low + high) / 2;

            mergeSort(arr, low, mid);

            mergeSort(arr, mid + 1, high);

            merge(arr, low, mid, high);
        }
    }

    static void merge(int[] arr, int low, int mid, int high) {

        int[] temp = new int[high - low + 1];

        int i = low;
        int j = mid + 1;
        int k = 0;

        while (i <= mid && j <= high) {

            if (arr[i] <= arr[j]) {
                temp[k++] = arr[i++];
            }

            else {
                temp[k++] = arr[j++];
            }
        }

        while (i <= mid) {
            temp[k++] = arr[i++];
        }

        while (j <= high) {
            temp[k++] = arr[j++];
        }

        for (i = low, k = 0; i <= high; i++, k++) {
            arr[i] = temp[k];
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        mergeSort(arr, 0, n - 1);

        System.out.println("Sorted Array:");

        for (int i = 0; i < n; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}



5. Sample Output
Enter number of elements: 5
Enter elements:
5 2 8 1 3
Sorted Array:
1 2 3 5 8


6. Complexity
Case	Time Complexity
Best Case	O(n log n)
Average Case	O(n log n)
Worst Case	O(n log n)

- Space Complexity: O(n), because an extra temporary array is used during merging.
7. Inference
Merge Sort divides the array into smaller parts, sorts them recursively, and combines them to produce a sorted array.
8. Conclusion
Thus, Merge Sort was successfully implemented using the Divide and Conquer technique.

Small correction to Experiment 4's sample output: The code splits the right leaf again when inserting the final key, so the correct output is:
B+ Tree Structure:
Level 0: 10 12
Level 1: 5 6
Level 1: 10
Level 1: 12 20
Leaf Nodes: [ 5 6 ] -> [ 10 ] -> [ 12 20 ] -> NULL


Use this output in your journal for the given code.

Experiment 7: Quick Sort
1. Aim
To implement Quick Sort using the Divide and Conquer technique.
2. Theory
Quick Sort is a sorting algorithm based on Divide and Conquer.

It selects one element as a pivot and places it in its correct sorted position.
- Elements smaller than the pivot are placed on its left.
- Elements greater than the pivot are placed on its right.
- The same process is repeated recursively for both sides.
3. Algorithm
1. Start.
2. Read the number of elements and array.
3. Select the last element as the pivot.
4. Rearrange the array so smaller elements are on the left and larger elements are on the right.
5. Place the pivot in its correct position.
6. Recursively apply Quick Sort to the left part.
7. Recursively apply Quick Sort to the right part.
8. Display the sorted array.
9. Stop.
4. Java Code

import java.util.Scanner;

public class Main {

    static int partition(int[] arr, int low, int high) {

        int pivot = arr[high];

        int i = low - 1;

        for (int j = low; j < high; j++) {

            if (arr[j] < pivot) {

                i++;

                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }

    static void quickSort(int[] arr, int low, int high) {

        if (low < high) {

            int pi = partition(arr, low, high);

            quickSort(arr, low, pi - 1);

            quickSort(arr, pi + 1, high);
        }
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of elements: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter elements:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        quickSort(arr, 0, n - 1);

        System.out.println("Sorted Array:");

        for (int i = 0; i < n; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}



5. Sample Output
Enter number of elements: 5
Enter elements:
5 2 8 1 3
Sorted Array:
1 2 3 5 8


6. Complexity
Case	Time Complexity
Best Case	O(n log n)
Average Case	O(n log n)
Worst Case	O(n²)

- Space Complexity: O(log n) on average due to recursive calls; O(n) in the worst case.
7. Inference
Quick Sort sorts elements by selecting a pivot and partitioning the array into smaller and larger elements.
8. Conclusion
Thus, Quick Sort was successfully implemented using the Divide and Conquer technique.

Experiment 8: Fractional Knapsack using Greedy Algorithm
1. Aim
To implement the Fractional Knapsack problem using the Greedy Algorithm.
2. Theory
Fractional Knapsack is an optimization problem in which we select items to get maximum profit without exceeding the bag's capacity.

Each item has:
- Weight
- Profit
In this problem, we are allowed to take a fraction of an item.

The greedy approach is to calculate the profit-to-weight ratio of each item and select items in descending order of this ratio.
\[
Ratio=\frac{Profit}{Weight}
\]

3. Algorithm
1. Start.
2. Store the weight and profit of each item.
3. Calculate the profit-to-weight ratio.
4. Sort the items in descending order of ratio.
5. Initialize total profit to zero.
6. Select the item if its weight fits in the remaining capacity.
7. Otherwise, take the required fraction of the item.
8. Add the profit to the total profit.
9. Display the maximum profit.
10. Stop.
4. Java Code

public class Main {

    public static void main(String[] args) {

        int[] weight = {10, 20, 30};
        int[] profit = {60, 100, 120};

        int capacity = 50;
        int n = weight.length;

        double[][] items = new double[n][3];

        // Calculate profit/weight ratio
        for (int i = 0; i < n; i++) {
            items[i][0] = weight[i];
            items[i][1] = profit[i];
            items[i][2] = (double) profit[i] / weight[i];
        }

        // Sort items according to ratio
        for (int i = 0; i < n - 1; i++) {

            for (int j = i + 1; j < n; j++) {

                if (items[i][2] < items[j][2]) {

                    double[] temp = items[i];
                    items[i] = items[j];
                    items[j] = temp;
                }
            }
        }

        double totalProfit = 0;

        // Select items
        for (int i = 0; i < n; i++) {

            if (items[i][0] <= capacity) {

                totalProfit += items[i][1];
                capacity -= items[i][0];
            }

            else {

                totalProfit += items[i][2] * capacity;
                break;
            }
        }

        System.out.println("Maximum Profit = " + totalProfit);
    }
}



5. Sample Output
Maximum Profit = 240.0


6. Complexity
- Time Complexity: O(n²), because we use nested loops to sort the items.
- Space Complexity: O(n), because we use a 2D array to store item details.
7. Inference
The Greedy Algorithm selects items with the highest profit-to-weight ratio first to maximize the total profit.
8. Conclusion
Thus, the Fractional Knapsack problem was successfully implemented using the Greedy Algorithm.

Experiment 9: Job Sequencing with Deadlines using Greedy Algorithm
1. Aim
To implement Job Sequencing with Deadlines using the Greedy Algorithm.
2. Theory
Job Sequencing is an optimization problem in which each job has a deadline and a profit.

Each job takes one unit of time.

The objective is to schedule jobs before their deadlines to obtain maximum profit.

The greedy approach is:
- Sort jobs in descending order of profit.
- Schedule each job in the latest available slot before its deadline.
3. Algorithm
1. Start.
2. Store job IDs, deadlines and profits.
3. Sort jobs in descending order of profit.
4. Find the maximum deadline.
5. Create an array of time slots.
6. For each job, check for an empty slot starting from its deadline and moving backwards.
7. If a slot is available, schedule the job and add its profit.
8. Display the scheduled jobs and maximum profit.
9. Stop.
4. Java Code

public class Main {

    public static void main(String[] args) {

        char[] job = {'A', 'B', 'C', 'D', 'E'};
        int[] deadline = {2, 1, 2, 1, 3};
        int[] profit = {100, 50, 10, 20, 30};

        int n = job.length;

        // Sort jobs according to profit
        for (int i = 0; i < n - 1; i++) {

            for (int j = i + 1; j < n; j++) {

                if (profit[i] < profit[j]) {

                    int temp = profit[i];
                    profit[i] = profit[j];
                    profit[j] = temp;

                    temp = deadline[i];
                    deadline[i] = deadline[j];
                    deadline[j] = temp;

                    char t = job[i];
                    job[i] = job[j];
                    job[j] = t;
                }
            }
        }

        // Find maximum deadline
        int maxDeadline = 0;

        for (int i = 0; i < n; i++) {

            if (deadline[i] > maxDeadline) {
                maxDeadline = deadline[i];
            }
        }

        // Create time slots
        char[] slots = new char[maxDeadline];

        int totalProfit = 0;

        // Schedule jobs
        for (int i = 0; i < n; i++) {

            for (int j = deadline[i] - 1; j >= 0; j--) {

                if (slots[j] == '\0') {

                    slots[j] = job[i];
                    totalProfit += profit[i];

                    break;
                }
            }
        }

        // Display scheduled jobs
        System.out.print("Scheduled Jobs: ");

        for (int i = 0; i < maxDeadline; i++) {

            if (slots[i] != '\0') {
                System.out.print(slots[i] + " ");
            }
        }

        System.out.println("\nMaximum Profit = " + totalProfit);
    }
}



5. Sample Output
Scheduled Jobs: B A E
Maximum Profit = 180


6. Complexity
- Time Complexity: O(n²), assuming the maximum deadline is at most n. Sorting and scheduling both take at most O(n²).
- Space Complexity: O(n) for the time-slot array when maximum deadline is at most n.
7. Inference
The Greedy Algorithm schedules jobs with higher profits first and places them in the latest available slots before their deadlines.
8. Conclusion
Thus, Job Sequencing with Deadlines was successfully implemented using the Greedy Algorithm.


Experiment 10: 0/1 Knapsack using Dynamic Programming
1. Aim
To implement the 0/1 Knapsack problem using Dynamic Programming.
2. Theory
0/1 Knapsack is an optimization problem in which we select items to obtain maximum profit without exceeding the capacity of the bag.

Each item has a weight and profit.

We have only two choices for each item:
- 1 → Select the complete item.
- 0 → Do not select the item.
We cannot take a fraction of an item.

Dynamic Programming is used to store previously calculated results and avoid repeated calculations.

The formula is:

When the item fits:
\[
dp[i][w]=\max(profit[i-1]+dp[i-1][w-weight[i-1]],dp[i-1][w])
\]

When the item does not fit:
\[
dp[i][w]=dp[i-1][w]
\]

3. Algorithm
1. Start.
2. Store the weight and profit of each item.
3. Read the capacity of the knapsack.
4. Create a 2D DP table.
5. Traverse each item and each possible capacity.
6. Check whether the current item fits.
7. If it fits, calculate the maximum profit by including or excluding the item.
8. Otherwise, copy the value from the previous row.
9. Display the maximum profit.
10. Stop.
4. Java Code

public class Main {

    public static void main(String[] args) {

        int[] weight = {10, 20, 30};
        int[] profit = {60, 100, 120};

        int capacity = 50;
        int n = weight.length;

        int[][] dp = new int[n + 1][capacity + 1];

        // Fill the DP table
        for (int i = 1; i <= n; i++) {

            for (int w = 1; w <= capacity; w++) {

                if (weight[i - 1] <= w) {

                    dp[i][w] = Math.max(
                        profit[i - 1] + dp[i - 1][w - weight[i - 1]],
                        dp[i - 1][w]
                    );
                }

                else {

                    dp[i][w] = dp[i - 1][w];
                }
            }
        }

        System.out.println("Maximum Profit = " + dp[n][capacity]);
    }
}



5. Sample Output
Maximum Profit = 220


Selected items:
- Item B: Weight 20, Profit 100.
- Item C: Weight 30, Profit 120.
Total weight = 50.

Maximum profit = 220.
6. Complexity
- Time Complexity: O(n × W), where n is the number of items and W is the knapsack capacity.
- Space Complexity: O(n × W), because a 2D DP table is used.
7. Inference
Dynamic Programming calculates the maximum profit by considering both possibilities: including or excluding each item.
8. Conclusion
Thus, the 0/1 Knapsack problem was successfully implemented using Dynamic Programming to obtain the maximum profit.

Experiment 11: Longest Common Subsequence using Dynamic Programming
1. Aim
To implement the Longest Common Subsequence (LCS) problem using Dynamic Programming.
2. Theory
Longest Common Subsequence is a problem in which we find the longest sequence of characters common to two strings while maintaining their original order.

Characters do not need to be continuous.

For example:
String 1 = ABCDGH
String 2 = AEDFHR


The longest common subsequence is:
ADH


Length of LCS = 3.

Dynamic Programming is used to store the results of smaller subproblems in a 2D table.

The formula is:

When characters match:
\[
dp[i][j]=1+dp[i-1][j-1]
\]

When characters do not match:
\[
dp[i][j]=\max(dp[i-1][j],dp[i][j-1])
\]

3. Algorithm
1. Start.
2. Store the two input strings.
3. Find the lengths of both strings.
4. Create a 2D DP table.
5. Compare characters of both strings.
6. If characters match, add 1 to the diagonal value.
7. If characters do not match, take the maximum of the upper and left values.
8. Continue until the DP table is filled.
9. Display the length of LCS.
10. Trace backwards through the table to find the actual subsequence.
11. Display the LCS string.
12. Stop.
4. Java Code

public class Main {

    public static void main(String[] args) {

        String s1 = "ABCDGH";
        String s2 = "AEDFHR";

        int m = s1.length();
        int n = s2.length();

        int[][] dp = new int[m + 1][n + 1];

        // Fill the DP table
        for (int i = 1; i <= m; i++) {

            for (int j = 1; j <= n; j++) {

                if (s1.charAt(i - 1) == s2.charAt(j - 1)) {

                    dp[i][j] = 1 + dp[i - 1][j - 1];
                }

                else {

                    dp[i][j] = Math.max(
                        dp[i - 1][j],
                        dp[i][j - 1]
                    );
                }
            }
        }

        System.out.println("Length of LCS = " + dp[m][n]);

        // Find the LCS string
        String lcs = "";
        int i = m;
        int j = n;

        while (i > 0 && j > 0) {

            if (s1.charAt(i - 1) == s2.charAt(j - 1)) {

                lcs = s1.charAt(i - 1) + lcs;

                i--;
                j--;
            }

            else if (dp[i - 1][j] > dp[i][j - 1]) {

                i--;
            }

            else {

                j--;
            }
        }

        System.out.println("Longest Common Subsequence = " + lcs);
    }
}



5. Sample Output
Length of LCS = 3
Longest Common Subsequence = ADH


6. Complexity
- Time Complexity: O(m × n), because we compare characters using nested loops.
- Space Complexity: O(m × n), because we use a 2D DP table.
Here, m and n represent the lengths of the two strings.
7. Inference
Dynamic Programming helps find the longest common subsequence by comparing characters and storing the results of smaller subproblems.
8. Conclusion
Thus, the Longest Common Subsequence problem was successfully implemented using Dynamic Programming.
