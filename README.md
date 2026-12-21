# DS-lab-assignment

import java.io.*;
import java.util.*;

public class SmartCityNetworkPlanner {

    private static final double INF = Double.POSITIVE_INFINITY;
    private Scanner sc = new Scanner(System.in);
    private CityGraph graph = new CityGraph();
    private LocationHashTable directory = new LocationHashTable(23);

    public static void main(String[] args) {
        SmartCityNetworkPlanner app = new SmartCityNetworkPlanner();

        String file = args.length > 0 ? args[0] : "data/city.txt";

        try {
            app.graph.loadFromFile(file);
            app.rebuildDirectory();
            System.out.println("City data loaded successfully.");
        } catch (IOException e) {
            System.out.println("File not found. Loading sample city.");
            app.graph.loadSampleCity();
            app.rebuildDirectory();
        }

        app.runMenu();
    }

    // MAIN MENU
    private void runMenu() {
        while (true) {
            System.out.println("\n=================================");
            System.out.println(" SMART CITY NETWORK PLANNER");
            System.out.println("=================================");
            System.out.println("1. Location Directory (Hashing)");
            System.out.println("2. City Map (Graph)");
            System.out.println("3. Network Check (BFS and DFS)");
            System.out.println("4. Fibre Network Planner (MST)");
            System.out.println("5. Emergency Dispatch (Dijkstra)");
            System.out.println("6. Fire Station Planner (Floyd Warshall)");
            System.out.println("0. Exit");

            int choice = readInt("Enter choice: ");

            switch (choice) {
                case 1: locationDirectoryMenu(); break;
                case 2: cityMapMenu(); break;
                case 3: networkCheckMenu(); break;
                case 4: fibrePlannerMenu(); break;
                case 5: emergencyDispatchMenu(); break;
                case 6: fireStationMenu(); break;
                case 0:
                    System.out.println("Thank you!");
                    return;
                default:
                    System.out.println("Invalid choice.");
            }
        }
    }

    // MODULE 1: HASHING

    private void locationDirectoryMenu() {
        while (true) {
            System.out.println("\n--- LOCATION DIRECTORY ---");
            System.out.println("1. Search Location");
            System.out.println("2. Add Location");
            System.out.println("3. Delete Location");
            System.out.println("4. Display Hash Table");
            System.out.println("0. Back");

            int c = readInt("Choose: ");

            if (c == 0) return;

            if (c == 1) {
                String name = readLine("Enter location name: ");
                Integer index = directory.get(name);

                if (index == null)
                    System.out.println("Location not found.");
                else
                    showLocationDetails(index);

            } else if (c == 2) {
                String name = readLine("New location name: ");

                if (directory.get(name) != null) {
                    System.out.println("Location already exists.");
                    continue;
                }

                String type = readLine("Type (H/N): ").toUpperCase();

                if (!type.equals("H") && !type.equals("N")) {
                    System.out.println("Invalid type.");
                    continue;
                }

                graph.addLocation(name, type);
                rebuildDirectory();
                System.out.println("Location added.");

            } else if (c == 3) {
                String name = readLine("Enter location to delete: ");

                if (directory.get(name) == null) {
                    System.out.println("Location not found.");
                } else {
                    graph.removeLocation(name);
                    rebuildDirectory();
                    System.out.println("Location deleted.");
                }

            } else if (c == 4) {
                directory.display();
            }
        }
    }

    private void showLocationDetails(int index) {
        Location loc = graph.locations.get(index);

        System.out.println("Name: " + loc.name);
        System.out.println("Type: " +
                (loc.type.equals("H") ? "Hospital" : "Normal"));

        System.out.println("Connected Roads:");

        boolean found = false;

        for (Edge e : graph.edges) {
            if (e.u == index || e.v == index) {
                int other = e.u == index ? e.v : e.u;

                System.out.println(
                    graph.locations.get(other).name +
                    " : " + e.weight + " km"
                );

                found = true;
            }
        }

        if (!found)
            System.out.println("No connected roads.");
    }

    private void rebuildDirectory() {
        directory.clear();

        for (int i = 0; i < graph.locations.size(); i++) {
            directory.put(graph.locations.get(i).name, i);
        }
    }

    // MODULE 2: GRAPH REPRESENTATION

    private void cityMapMenu() {
        while (true) {
            System.out.println("\n--- CITY MAP ---");
            System.out.println("1. Adjacency List");
            System.out.println("2. Adjacency Matrix");
            System.out.println("3. Add Road");
            System.out.println("4. Remove Road");
            System.out.println("5. City Statistics");
            System.out.println("0. Back");

            int c = readInt("Choose: ");

            if (c == 0) return;

            switch (c) {
                case 1:
                    graph.displayAdjacencyList();
                    break;

                case 2:
                    graph.displayAdjacencyMatrix();
                    break;

                case 3:
                    String a = readLine("First location: ");
                    String b = readLine("Second location: ");
                    double w = readDouble("Distance in km: ");

                    if (graph.addRoad(a, b, w))
                        System.out.println("Road added.");
                    else
                        System.out.println("Could not add road.");
                    break;

                case 4:
                    a = readLine("First location: ");
                    b = readLine("Second location: ");

                    if (graph.removeRoad(a, b))
                        System.out.println("Road removed.");
                    else
                        System.out.println("Road not found.");
                    break;

                case 5:
                    graph.displayStatistics();
                    break;

                default:
                    System.out.println("Invalid choice.");
            }
        }
    }

    // MODULE 3: BFS AND DFS

    private void networkCheckMenu() {
        while (true) {
            System.out.println("\n--- NETWORK CHECK ---");
            System.out.println("1. BFS and DFS");
            System.out.println("2. Check Connectivity");
            System.out.println("3. Fewest Roads Path");
            System.out.println("0. Back");

            int c = readInt("Choose: ");

            if (c == 0) return;

            if (c == 1) {
                int start = graph.requireIndex(
                        readLine("Starting location: "));

                if (start >= 0) {
                    System.out.println("BFS: " + graph.names(graph.bfs(start)));
                    System.out.println("DFS: " + graph.names(graph.dfs(start)));
                }

            } else if (c == 2) {
                List<List<Integer>> components = graph.components();

                if (components.size() == 1) {
                    System.out.println("The city is connected.");
                } else {
                    System.out.println("The city is not connected.");

                    for (int i = 0; i < components.size(); i++) {
                        System.out.println("Area " + (i + 1) +
                                ": " + graph.names(components.get(i)));
                    }
                }

            } else if (c == 3) {
                int s = graph.requireIndex(readLine("Start: "));
                int t = graph.requireIndex(readLine("Destination: "));

                if (s >= 0 && t >= 0) {
                    List<Integer> path = graph.fewestRoadsPath(s, t);

                    if (path.isEmpty())
                        System.out.println("No route exists.");
                    else
                        System.out.println("Path: " + graph.pathNames(path));
                }
            }
        }
    }

    // MODULE 4: KRUSKAL AND PRIM

    private void fibrePlannerMenu() {
        System.out.println("\n--- FIBRE NETWORK PLANNER ---");

        graph.kruskalMST();

        int start = graph.requireIndex(
                readLine("Central office for Prim: "));

        if (start >= 0)
            graph.primMST(start);
    }

    // MODULE 5: DIJKSTRA

    private void emergencyDispatchMenu() {
        System.out.println("\n--- EMERGENCY DISPATCH ---");

        int emergency = graph.requireIndex(
                readLine("Emergency location: "));

        if (emergency < 0) return;

        DispatchResult original = graph.nearestHospital(emergency);

        if (original == null) {
            System.out.println("No hospital can reach this location.");
            return;
        }

        System.out.println("Nearest Hospital: " +
                graph.locations.get(original.hospital).name);

        System.out.println("Route: " +
                graph.pathNames(original.path));

        System.out.println("Distance: " +
                original.distance + " km");

        String answer = readLine("Close a road? (y/n): ");

        if (answer.equalsIgnoreCase("y")) {
            String a = readLine("First location: ");
            String b = readLine("Second location: ");

            Edge removed = graph.removeRoadAndReturn(a, b);

            if (removed == null) {
                System.out.println("Road not found.");
                return;
            }

            DispatchResult changed =
                    graph.nearestHospital(emergency);

            if (changed == null) {
                System.out.println("No hospital reachable now.");
            } else {
                System.out.println("New route: " +
                        graph.pathNames(changed.path));

                System.out.println("New distance: " +
                        changed.distance + " km");

                System.out.println("Distance change: " +
                        (changed.distance - original.distance) + " km");
            }
        }
    }

    // MODULE 6: FLOYD WARSHALL

    private void fireStationMenu() {
        System.out.println("\n--- FIRE STATION PLANNER ---");

        FloydResult result = graph.floydWarshall();

        graph.displayDistanceMatrix(result.dist);

        int s = graph.requireIndex(readLine("Start location: "));
        int t = graph.requireIndex(readLine("Destination: "));

        if (s >= 0 && t >= 0) {
            List<Integer> path = graph.floydPath(s, t, result.next);

            if (path.isEmpty())
                System.out.println("No route exists.");
            else {
                System.out.println("Shortest path: " +
                        graph.pathNames(path));

                System.out.println("Distance: " +
                        result.dist[s][t] + " km");
            }
        }

        int best = -1;
        double bestDistance = INF;

        for (int i = 0; i < graph.locations.size(); i++) {
            double farthest = 0;

            for (int j = 0; j < graph.locations.size(); j++) {
                farthest = Math.max(farthest, result.dist[i][j]);
            }

            if (farthest < bestDistance) {
                bestDistance = farthest;
                best = i;
            }
        }

        if (best >= 0 && bestDistance < INF) {
            System.out.println("Recommended Fire Station Location: " +
                    graph.locations.get(best).name);

            System.out.println("Farthest distance: " +
                    bestDistance + " km");
        } else {
            System.out.println("No single location can reach every area.");
        }
    }

    // INPUT METHODS

    private String readLine(String prompt) {
        System.out.print(prompt);
        return sc.nextLine().trim();
    }

    private int readInt(String prompt) {
        while (true) {
            try {
                return Integer.parseInt(readLine(prompt));
            } catch (NumberFormatException e) {
                System.out.println("Enter a valid number.");
            }
        }
    }

    private double readDouble(String prompt) {
        while (true) {
            try {
                double x = Double.parseDouble(readLine(prompt));

                if (x > 0 && Double.isFinite(x))
                    return x;

            } catch (NumberFormatException e) {
                // Ask again below.
            }

            System.out.println("Enter a positive distance.");
        }
    }

    // DATA STRUCTURES

    static class Location {
        String name, type;

        Location(String name, String type) {
            this.name = name;
            this.type = type;
        }
    }

    static class Edge {
        int u, v;
        double weight;

        Edge(int u, int v, double weight) {
            this.u = u;
            this.v = v;
            this.weight = weight;
        }
    }

    static class Adj {
        int to;
        double weight;

        Adj(int to, double weight) {
            this.to = to;
            this.weight = weight;
        }
    }

    static class DispatchResult {
        int hospital;
        double distance;
        List<Integer> path;

        DispatchResult(int h, double d, List<Integer> p) {
            hospital = h;
            distance = d;
            path = p;
        }
    }

    static class FloydResult {
        double[][] dist;
        int[][] next;

        FloydResult(double[][] d, int[][] n) {
            dist = d;
            next = n;
        }
    }

    // CUSTOM HASH TABLE WITH SEPARATE CHAINING

    static class LocationHashTable {

        static class Entry {
            String key;
            int value;
            Entry next;

            Entry(String k, int v) {
                key = k;
                value = v;
            }
        }

        Entry[] buckets;
        int size, collisions;

        LocationHashTable(int capacity) {
            buckets = new Entry[capacity];
        }

        int hash(String key) {
            int h = 0;

            for (int i = 0; i < key.length(); i++)
                h = (31 * h + key.charAt(i)) & 0x7fffffff;

            return h % buckets.length;
        }

        void clear() {
            Arrays.fill(buckets, null);
            size = 0;
            collisions = 0;
        }

        void put(String key, int value) {
            int index = hash(key);
            Entry current = buckets[index];

            if (current != null)
                collisions++;

            while (current != null) {
                if (current.key.equalsIgnoreCase(key)) {
                    current.value = value;
                    return;
                }

                current = current.next;
            }

            Entry e = new Entry(key, value);
            e.next = buckets[index];
            buckets[index] = e;
            size++;
        }

        Integer get(String key) {
            int index = hash(key);
            Entry current = buckets[index];

            while (current != null) {
                if (current.key.equalsIgnoreCase(key))
                    return current.value;

                current = current.next;
            }

            return null;
        }

        void display() {
            System.out.println("\nHASH TABLE");

            for (int i = 0; i < buckets.length; i++) {
                System.out.print(i + ": ");

                Entry current = buckets[i];

                if (current == null)
                    System.out.print("Empty");

                while (current != null) {
                    System.out.print(current.key +
                            "[index=" + current.value + "]");

                    if (current.next != null)
                        System.out.print(" -> ");

                    current = current.next;
                }

                System.out.println();
            }

            System.out.println("Entries: " + size);
            System.out.println("Collisions: " + collisions);
            System.out.println("Load factor: " +
                    (double) size / buckets.length);
        }
    }

    // CUSTOM MIN HEAP

    static class MinHeap {

        static class Item {
            int vertex;
            double key;

            Item(int v, double k) {
                vertex = v;
                key = k;
            }
        }

        ArrayList<Item> heap = new ArrayList<>();

        boolean isEmpty() {
            return heap.isEmpty();
        }

        void add(int v, double key) {
            heap.add(new Item(v, key));

            int i = heap.size() - 1;

            while (i > 0) {
                int p = (i - 1) / 2;

                if (heap.get(p).key <= heap.get(i).key)
                    break;

                swap(i, p);
                i = p;
            }
        }

        Item removeMin() {
            if (heap.isEmpty())
                return null;

            Item result = heap.get(0);
            Item last = heap.remove(heap.size() - 1);

            if (!heap.isEmpty()) {
                heap.set(0, last);
                heapify(0);
            }

            return result;
        }

        void heapify(int i) {
            while (true) {
                int l = 2 * i + 1;
                int r = 2 * i + 2;
                int smallest = i;

                if (l < heap.size() &&
                        heap.get(l).key < heap.get(smallest).key)
                    smallest = l;

                if (r < heap.size() &&
                        heap.get(r).key < heap.get(smallest).key)
                    smallest = r;

                if (smallest == i)
                    break;

                swap(i, smallest);
                i = smallest;
            }
        }

        void swap(int i, int j) {
            Item temp = heap.get(i);
            heap.set(i, heap.get(j));
            heap.set(j, temp);
        }
    }

    // DISJOINT SET / UNION FIND

    static class DSU {
        int[] parent, rank;

        DSU(int n) {
            parent = new int[n];
            rank = new int[n];

            for (int i = 0; i < n; i++)
                parent[i] = i;
        }

        int find(int x) {
            if (parent[x] != x)
                parent[x] = find(parent[x]);

            return parent[x];
        }

        boolean union(int a, int b) {
            a = find(a);
            b = find(b);

            if (a == b)
                return false;

            if (rank[a] < rank[b])
                parent[a] = b;

            else if (rank[a] > rank[b])
                parent[b] = a;

            else {
                parent[b] = a;
                rank[a]++;
            }

            return true;
        }
    }

    // CITY GRAPH

    static class CityGraph {

        ArrayList<Location> locations = new ArrayList<>();
        ArrayList<Edge> edges = new ArrayList<>();

        int indexOf(String name) {
            for (int i = 0; i < locations.size(); i++) {
                if (locations.get(i).name.equalsIgnoreCase(name))
                    return i;
            }

            return -1;
        }

        int requireIndex(String name) {
            int i = indexOf(name);

            if (i < 0)
                System.out.println("Unknown location: " + name);

            return i;
        }

        void addLocation(String name, String type) {
            locations.add(new Location(name, type));
        }

        void removeLocation(String name) {
            int x = indexOf(name);

            if (x < 0)
                return;

            edges.removeIf(e -> e.u == x || e.v == x);

            for (Edge e : edges) {
                if (e.u > x) e.u--;
                if (e.v > x) e.v--;
            }

            locations.remove(x);
        }

        boolean addRoad(String a, String b, double w) {
            int u = indexOf(a);
            int v = indexOf(b);

            if (u < 0 || v < 0 || u == v || w <= 0)
                return false;

            for (Edge e : edges) {
                if ((e.u == u && e.v == v) ||
                    (e.u == v && e.v == u))
                    return false;
            }

            edges.add(new Edge(u, v, w));
            return true;
        }

        boolean removeRoad(String a, String b) {
            return removeRoadAndReturn(a, b) != null;
        }

        Edge removeRoadAndReturn(String a, String b) {
            int u = indexOf(a);
            int v = indexOf(b);

            if (u < 0 || v < 0)
                return null;

            for (int i = 0; i < edges.size(); i++) {
                Edge e = edges.get(i);

                if ((e.u == u && e.v == v) ||
                    (e.u == v && e.v == u))
                    return edges.remove(i);
            }

            return null;
        }

        ArrayList<ArrayList<Adj>> adjacency() {
            ArrayList<ArrayList<Adj>> adj = new ArrayList<>();

            for (int i = 0; i < locations.size(); i++)
                adj.add(new ArrayList<>());

            for (Edge e : edges) {
                adj.get(e.u).add(new Adj(e.v, e.weight));
                adj.get(e.v).add(new Adj(e.u, e.weight));
            }

            return adj;
        }

        // LOAD CITY FILE

        void loadFromFile(String file) throws IOException {
            try (BufferedReader br =
                    new BufferedReader(new FileReader(file))) {

                String[] nm = br.readLine().trim().split("\\s+");

                int n = Integer.parseInt(nm[0]);
                int m = Integer.parseInt(nm[1]);

                locations.clear();
                edges.clear();

                for (int i = 0; i < n; i++) {
                    String[] p = br.readLine().trim().split("\\s+");
                    addLocation(p[0], p[1]);
                }

                for (int i = 0; i < m; i++) {
                    String[] p = br.readLine().trim().split("\\s+");

                    addRoad(p[0], p[1],
                            Double.parseDouble(p[2]));
                }
            }
        }

        // SAMPLE CITY

        void loadSampleCity() {
            String[][] ls = {
                {"Central_Hospital","H"},
                {"North_Sector","N"},
                {"East_Sector","N"},
                {"West_Sector","N"},
                {"South_Sector","N"},
                {"City_Market","N"},
                {"Tech_University","N"},
                {"Fire_Station","N"},
                {"Airport","N"},
                {"Bus_Terminal","N"},
                {"Community_Clinic","H"},
                {"Industrial_Area","N"},
                {"City_Park","N"},
                {"Sports_Stadium","N"},
                {"Lake_View","N"}
            };

            String[][] es = {
                {"Central_Hospital","North_Sector","2.1"},
                {"North_Sector","East_Sector","2.8"},
                {"East_Sector","City_Market","1.5"},
                {"Central_Hospital","Tech_University","4.0"},
                {"Tech_University","City_Market","2.2"},
                {"Tech_University","Community_Clinic","1.2"},
                {"Community_Clinic","City_Market","3.0"},
                {"North_Sector","Tech_University","3.6"},
                {"Central_Hospital","West_Sector","3.2"},
                {"West_Sector","South_Sector","2.4"},
                {"South_Sector","City_Market","3.1"},
                {"West_Sector","Fire_Station","1.8"},
                {"Fire_Station","Airport","5.0"},
                {"Airport","Bus_Terminal","2.7"},
                {"Bus_Terminal","East_Sector","4.2"},
                {"South_Sector","Industrial_Area","2.6"},
                {"Industrial_Area","Airport","3.8"},
                {"Industrial_Area","City_Park","2.0"},
                {"City_Park","Lake_View","1.7"},
                {"Lake_View","Sports_Stadium","2.3"},
                {"Sports_Stadium","Community_Clinic","4.1"},
                {"City_Park","Bus_Terminal","3.5"},
                {"Lake_View","East_Sector","4.6"},
                {"Sports_Stadium","City_Market","3.9"},
                {"Fire_Station","South_Sector","3.3"},
                {"Tech_University","Sports_Stadium","4.4"},
                {"North_Sector","West_Sector","3.7"}
            };

            locations.clear();
            edges.clear();

            for (String[] x : ls)
                addLocation(x[0], x[1]);

            for (String[] e : es)
                addRoad(e[0], e[1], Double.parseDouble(e[2]));
        }

        // DISPLAY GRAPH

        void displayAdjacencyList() {
            ArrayList<ArrayList<Adj>> adj = adjacency();

            System.out.println("\nADJACENCY LIST");

            for (int i = 0; i < locations.size(); i++) {
                System.out.print(locations.get(i).name + " -> ");

                for (Adj a : adj.get(i))
                    System.out.print(locations.get(a.to).name +
                            "(" + a.weight + " km)  ");

                System.out.println();
            }
        }

        void displayAdjacencyMatrix() {
            int n = locations.size();

            double[][] mat = new double[n][n];

            for (double[] row : mat)
                Arrays.fill(row, INF);

            for (int i = 0; i < n; i++)
                mat[i][i] = 0;

            for (Edge e : edges) {
                mat[e.u][e.v] = e.weight;
                mat[e.v][e.u] = e.weight;
            }

            System.out.println("\nADJACENCY MATRIX");

            for (Location l : locations)
                System.out.printf("%-15s", l.name);

            System.out.println();

            for (int i = 0; i < n; i++) {
                System.out.printf("%-15s", locations.get(i).name);

                for (int j = 0; j < n; j++) {
                    if (Double.isInfinite(mat[i][j]))
                        System.out.printf("%-15s", "INF");
                    else
                        System.out.printf("%-15.1f", mat[i][j]);
                }

                System.out.println();
            }
        }

        void displayStatistics() {
            ArrayList<ArrayList<Adj>> adj = adjacency();

            int busiest = -1;
            int max = -1;

            for (int i = 0; i < adj.size(); i++) {
                if (adj.get(i).size() > max) {
                    max = adj.get(i).size();
                    busiest = i;
                }
            }

            System.out.println("Locations: " + locations.size());
            System.out.println("Roads: " + edges.size());

            if (busiest >= 0)
                System.out.println("Busiest junction: " +
                        locations.get(busiest).name +
                        " (" + max + " roads)");
        }

        String names(List<Integer> ids) {
            ArrayList<String> result = new ArrayList<>();

            for (int i : ids)
                result.add(locations.get(i).name);

            return result.toString();
        }

        String pathNames(List<Integer> ids) {
            ArrayList<String> result = new ArrayList<>();

            for (int i : ids)
                result.add(locations.get(i).name);

            return String.join(" -> ", result);
        }

        // BFS

        List<Integer> bfs(int start) {
            ArrayList<ArrayList<Adj>> adj = adjacency();

            boolean[] visited = new boolean[locations.size()];
            ArrayList<Integer> order = new ArrayList<>();
            Queue<Integer> q = new ArrayDeque<>();

            q.add(start);
            visited[start] = true;

            while (!q.isEmpty()) {
                int u = q.remove();
                order.add(u);

                for (Adj a : adj.get(u)) {
                    if (!visited[a.to]) {
                        visited[a.to] = true;
                        q.add(a.to);
                    }
                }
            }

            return order;
        }

        // DFS

        List<Integer> dfs(int start) {
            ArrayList<ArrayList<Adj>> adj = adjacency();

            boolean[] visited = new boolean[locations.size()];
            ArrayList<Integer> order = new ArrayList<>();

            dfsVisit(start, adj, visited, order);

            return order;
        }

        void dfsVisit(int u, ArrayList<ArrayList<Adj>> adj,
                      boolean[] visited, List<Integer> order) {

            visited[u] = true;
            order.add(u);

            for (Adj a : adj.get(u)) {
                if (!visited[a.to])
                    dfsVisit(a.to, adj, visited, order);
            }
        }

        // CONNECTED COMPONENTS

        List<List<Integer>> components() {
            ArrayList<List<Integer>> result = new ArrayList<>();

            boolean[] visited = new boolean[locations.size()];

            for (int i = 0; i < visited.length; i++) {
                if (!visited[i])
                    result.add(bfsUnvisited(i, visited));
            }

            return result;
        }

        List<Integer> bfsUnvisited(int start, boolean[] visited) {
            ArrayList<Integer> result = new ArrayList<>();

            Queue<Integer> q = new ArrayDeque<>();
            ArrayList<ArrayList<Adj>> adj = adjacency();

            q.add(start);
            visited[start] = true;

            while (!q.isEmpty()) {
                int u = q.remove();
                result.add(u);

                for (Adj a : adj.get(u)) {
                    if (!visited[a.to]) {
                        visited[a.to] = true;
                        q.add(a.to);
                    }
                }
            }

            return result;
        }

        // FEWEST ROADS PATH

        List<Integer> fewestRoadsPath(int s, int t) {
            ArrayList<ArrayList<Adj>> adj = adjacency();

            int[] prev = new int[locations.size()];
            Arrays.fill(prev, -1);

            boolean[] visited = new boolean[locations.size()];
            Queue<Integer> q = new ArrayDeque<>();

            q.add(s);
            visited[s] = true;

            while (!q.isEmpty()) {
                int u = q.remove();

                if (u == t)
                    break;

                for (Adj a : adj.get(u)) {
                    if (!visited[a.to]) {
                        visited[a.to] = true;
                        prev[a.to] = u;
                        q.add(a.to);
                    }
                }
            }

            if (!visited[t])
                return Collections.emptyList();

            return reconstruct(s, t, prev);
        }

        // KRUSKAL

        void kruskalMST() {
            System.out.println("\nKRUSKAL'S ALGORITHM");

            ArrayList<Edge> sorted = new ArrayList<>(edges);

            sorted.sort(Comparator.comparingDouble(e -> e.weight));

            DSU dsu = new DSU(locations.size());

            double total = 0;
            int accepted = 0;

            for (Edge e : sorted) {
                String edge = locations.get(e.u).name +
                        " - " + locations.get(e.v).name;

                if (dsu.union(e.u, e.v)) {
                    System.out.println("ACCEPT: " + edge +
                            " (" + e.weight + " km)");

                    total += e.weight;
                    accepted++;
                } else {
                    System.out.println("REJECT: " + edge +
                            " because it creates a cycle.");
                }
            }

            if (accepted != locations.size() - 1)
                System.out.println("Graph is disconnected.");

            System.out.println("Kruskal Total: " + total + " km");
        }

        // PRIM

        void primMST(int start) {
            System.out.println("\nPRIM'S ALGORITHM");

            ArrayList<ArrayList<Adj>> adj = adjacency();

            int n = locations.size();

            boolean[] in = new boolean[n];
            double[] key = new double[n];
            int[] parent = new int[n];

            Arrays.fill(key, INF);
            Arrays.fill(parent, -1);

            MinHeap heap = new MinHeap();

            key[start] = 0;
            heap.add(start, 0);

            double total = 0;
            int count = 0;

            while (!heap.isEmpty()) {
                MinHeap.Item item = heap.removeMin();

                int u = item.vertex;

                if (in[u])
                    continue;

                in[u] = true;
                count++;

                if (parent[u] != -1) {
                    System.out.println(
                            locations.get(parent[u]).name +
                            " - " + locations.get(u).name +
                            " : " + key[u] + " km");

                    total += key[u];
                }

                for (Adj a : adj.get(u)) {
                    if (!in[a.to] && a.weight < key[a.to]) {
                        key[a.to] = a.weight;
                        parent[a.to] = u;
                        heap.add(a.to, key[a.to]);
                    }
                }
            }

            if (count < n)
                System.out.println("Graph is disconnected.");

            System.out.println("Prim Total: " + total + " km");
        }

        // DIJKSTRA: NEAREST HOSPITAL

        DispatchResult nearestHospital(int target) {
            int n = locations.size();

            ArrayList<ArrayList<Adj>> adj = adjacency();

            double[] dist = new double[n];
            int[] prev = new int[n];
            boolean[] done = new boolean[n];

            Arrays.fill(dist, INF);
            Arrays.fill(prev, -1);

            dist[target] = 0;

            for (int k = 0; k < n; k++) {
                int u = -1;

                for (int i = 0; i < n; i++) {
                    if (!done[i] &&
                        (u == -1 || dist[i] < dist[u]))
                        u = i;
                }

                if (u == -1 || Double.isInfinite(dist[u]))
                    break;

                done[u] = true;

                for (Adj a : adj.get(u)) {
                    if (dist[u] + a.weight < dist[a.to]) {
                        dist[a.to] = dist[u] + a.weight;
                        prev[a.to] = u;
                    }
                }
            }

            int best = -1;

            for (int i = 0; i < n; i++) {
                if (locations.get(i).type.equals("H") &&
                    (best == -1 || dist[i] < dist[best]))
                    best = i;
            }

            if (best == -1 || Double.isInfinite(dist[best]))
                return null;

            ArrayList<Integer> path = new ArrayList<>();

            int cur = best;
            path.add(cur);

            while (cur != target) {
                cur = prev[cur];

                if (cur < 0)
                    return null;

                path.add(cur);
            }

            return new DispatchResult(best, dist[best], path);
        }

        // FLOYD WARSHALL

        FloydResult floydWarshall() {
            int n = locations.size();

            double[][] d = new double[n][n];
            int[][] next = new int[n][n];

            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    d[i][j] = i == j ? 0 : INF;
                    next[i][j] = i == j ? i : -1;
                }
            }

            for (Edge e : edges) {
                d[e.u][e.v] = e.weight;
                d[e.v][e.u] = e.weight;

                next[e.u][e.v] = e.v;
                next[e.v][e.u] = e.u;
            }

            for (int k = 0; k < n; k++) {
                for (int i = 0; i < n; i++) {
                    for (int j = 0; j < n; j++) {

                        if (d[i][k] < INF &&
                            d[k][j] < INF &&
                            d[i][k] + d[k][j] < d[i][j]) {

                            d[i][j] = d[i][k] + d[k][j];
                            next[i][j] = next[i][k];
                        }
                    }
                }
            }

            return new FloydResult(d, next);
        }

        void displayDistanceMatrix(double[][] d) {
            System.out.println("\nSHORTEST DISTANCE MATRIX");

            for (Location l : locations)
                System.out.printf("%-15s", l.name);

            System.out.println();

            for (int i = 0; i < locations.size(); i++) {
                System.out.printf("%-15s", locations.get(i).name);

                for (int j = 0; j < locations.size(); j++) {
                    if (Double.isInfinite(d[i][j]))
                        System.out.printf("%-15s", "INF");
                    else
                        System.out.printf("%-15.1f", d[i][j]);
                }

                System.out.println();
            }
        }

        // SHORTEST PATH USING FLOYD WARSHALL

        List<Integer> floydPath(int s, int t, int[][] next) {
            if (next[s][t] < 0)
                return Collections.emptyList();

            ArrayList<Integer> path = new ArrayList<>();
            path.add(s);

            int guard = 0;

            while (s != t && guard++ <= locations.size()) {
                s = next[s][t];

                if (s < 0)
                    return Collections.emptyList();

                path.add(s);
            }

            return s == t ? path : Collections.emptyList();
        }

        // RECONSTRUCT PATH

        List<Integer> reconstruct(int s, int t, int[] prev) {
            ArrayList<Integer> path = new ArrayList<>();

            for (int at = t; at != -1; at = prev[at]) {
                path.add(at);

                if (at == s)
                    break;
            }

            if (path.get(path.size() - 1) != s)
                return Collections.emptyList();

            Collections.reverse(path);

            return path;
        }
    }
}
