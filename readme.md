You are going to simulate a smart robot who aims to collect artifacts in a labyrinth with at most 10 rooms, including the entrance room. Each room can have at most 10 artifacts except the entrance room, which is empty. Each artifact has a weight (an integer number greater than 0kg) and a value (an integer amount greater than 0 TL). Since the artifacts are indivisible, the robot should either take it or leave it (Hint: 1-0 Knapsack Problem). Unfortunately, your robot can take up to a limited weight from each room. The maximum weight that can be taken from each room is written on the rooms’ doors, so your robot knows it. The robot aims to find the longest path in the graph starting from the entrance room to maximize its gain.   Find the longest path in the labyrinth with topological sort 

Here is a simple input.txt structure  
 ![alt tag](https://cloud.githubusercontent.com/assets/22791026/24779056/794462e6-1b36-11e7-8af6-5e522d9f5c4e.PNG)

![alt tag](https://cloud.githubusercontent.com/assets/22791026/24779057/7ab8342c-1b36-11e7-92de-94847f441e0d.PNG)

Solving the Knapsack problem will give you 29 TL, 26 TL, 220 TL and 18 TL for each room. Note that these are not optimum solutions. Considering the adjacency matrix the following graph can be visualized for the labyrinth

![alt tag](https://cloud.githubusercontent.com/assets/22791026/24779156/28bb5dce-1b37-11e7-92db-07213f2bb6b7.PNG)

Output: The longest path is 1-2-3-4-5 and the total gain is 0+29+26+220+18=293TL  