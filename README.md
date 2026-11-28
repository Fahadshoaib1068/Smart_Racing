# Smart Racing Championship
 
Design and Analysis of Algorithms - Section SE-B
Fahad Shoaib - 24I-3148 (individual submission)
 
A 2D top-down racing game that demonstrates 12 algorithm families on a changing road network.
The player and three deterministic bots race over circuits modelled as graphs. No machine learning is used.
 
## Requirements
 
- JDK 21 (tested with Oracle OpenJDK 21.0.11)
- Maven 3.9+ (or IntelliJ IDEA, which bundles Maven)
- Internet access the first time, so Maven can download JavaFX 21 and JUnit 5
## Run the game
 
From the project folder (the one containing `pom.xml`):
 
    mvn javafx:run
 
In IntelliJ: open the folder as a Maven project, then run the Maven goal `javafx:run`
(Maven panel -> Plugins -> javafx -> javafx:run). Do not use the plain green arrow on `Main`,
because JavaFX needs the Maven plugin to start.
 
## Run the tests
 
    mvn test
 
All JUnit 5 tests pass. They cover graphs, routing, resources, events, sorting, track generation
and complete races (see the report, section 6).
 
## Run the five experiments
 
    mvn compile
    java -cp target/classes com.racing.experiments.ExperimentRunner
 
or run `ExperimentRunner.main()` from the IDE. It takes about 2-4 minutes; do not use the computer
meanwhile so the timings stay clean. Everything is written to the `results/` folder:
CSV tables (raw measurements), PNG charts, `tables.md` and `environment.txt`.
The folder shipped in this ZIP holds the results used in the report.
 
## How to use the game
 
1. **Main Menu:** Start Championship (3 circuits, points 25-18-15-12), Quick Race, Algorithm Lab,
   and settings (circuit, laps, route preset, generated-track seed, random incidents).
2. **Route Planner:** click a start vertex and a destination on the map, then use the buttons:
   BFS / DFS exploration, Dijkstra vs A* comparison with alternative routes, comparison of the four
   presets, the checkpoint plan for a lap, blocking a road to see replanning, and the resource advisor
   (refuelling DP, nitro pickups with Knapsack vs Greedy, shortcut value).
3. **Race:** cars drive themselves. You decide: route preset, avoid shortcuts, save or use nitro, and the
   refuelling mode. Use Start / Pause and the speed slider. Resource advice is available during the race.
4. **Championship dashboard:** standings (Merge Sort), last race, points per race, live top-k (heap),
   agreement of the three sorting methods, and a top-k against full-sort test.
5. **Algorithm Lab:** step through BFS, DFS, Dijkstra and A* on the current circuit (same classes as the
   game), plus Knapsack DP vs Greedy, sorting and top-k, the event queue, and the Prim / track generator.
Map symbols: S start, F finish line, numbers 1-10 checkpoints (visit in order), G fuel station,
N nitro pickup, x dead end. Cyan dashes = shortcut, arrow = one-way road, red = blocked,
orange = restricted, purple = oil. Letters on cars: P player, M Bot-Main, S Bot-Shortcut, D Bot-Shortest.
 
## Project layout
 
    src/main/java/com/racing/
      model/         Vertex, Edge, Graph, RaceResult, ChampionshipEntry
      algo/          Bfs, Dfs, Dijkstra, AStar, Knapsack, Greedy, RefuelPlanner, Prim, AlternativeRoutes,
                     MinHeap, MergeSort, QuickSort, HeapSort, TopK, AlgoStats, Route
      events/        EventQueue, EventManager, Event, EventType
      game/          CostModel, Circuits, RoutePlanner, RaceEngine, Championship, TrackGenerator, ...
      ui/            JavaFX screens
      experiments/   ExperimentRunner and the CSV / PNG writers
    src/test/java/   JUnit 5 tests
    results/         experiment output (CSV, PNG, tables.md, environment.txt)
    Technical_Report.pdf
 
## Where each mandatory algorithm is used
 
| Algorithm | Class | Used in the game |
|---|---|---|
| BFS | `algo.Bfs` | planner reachability / fewest roads, Lab |
| DFS | `algo.Dfs`, `algo.AlternativeRoutes` | cycles, components, dead ends, bounded alternative routes |
| Dijkstra | `algo.Dijkstra` | bots, checkpoint legs, replanning after closures |
| A* | `algo.AStar` | the player's route |
| Dynamic programming | `algo.Knapsack`, `algo.RefuelPlanner` | resource advisor, track validator |
| Greedy | `algo.Greedy` | resource advisor comparison |
| Backtracking | `game.TrackGenerator` | generated Circuit 4 |
| Prim | `algo.Prim` | MST backbone of generated tracks |
| Heap / priority queue | `algo.MinHeap`, `events.EventQueue`, `algo.TopK` | race events, top-k |
| Merge Sort | `algo.MergeSort` | standings and race ranking |
| Quick Sort, Heap Sort | `algo.QuickSort`, `algo.HeapSort` | agreement check, Lab, Experiment 5 |
 
## Acknowledgements
 
OpenJFX 21 (JavaFX) for the interface, JUnit 5 for tests, Apache Maven for the build, and the JDK
(`java.awt`, `ImageIO`) for the experiment charts. No code from other groups and no external art assets
were used; every graphic is drawn in code.
 
