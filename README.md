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


