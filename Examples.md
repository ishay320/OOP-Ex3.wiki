# Examples
#### code of making random graph
  ```python
g = DiGraph()
    for i in range(10):
        g.add_node(i)
    for i in range(20):
        a = randint(0,9)
        b = randint(0, 9)
        c = random()*10
        g.add_edge(a,b,c)
    g_algo = GraphAlgo(g)
    print(g)
    print("connected components: ",g_algo.connected_components())
    print("connected component with id 6: ",g_algo.connected_component(6))
    print("shortest path and distance from 2 to 8: ",g_algo.shortest_path(2,8))
    g_algo.plot_graph()

 ```
#### output
 ```output
Graph: |V|=10 , |E|=14
connected components:  [[0], [1], [2, 8], [3], [4], [5], [6], [7], [9]]
connected component with id 6:  [6]
shortest path and distance from 2 to 8:  (8.494552048919903, [2, 8])
 ```
#### plot:
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/example_plot_us.jpg)

## example of loading graph A4
  ```python
g_algo = GraphAlgo()
    g_algo.load_from_json("../data/A4")
    print(g_algo.get_graph())
    print("connected components: ", g_algo.connected_components())
    print("connected component with id 6: ", g_algo.connected_component(6))
    print("shortest path and distance from 2 to 8: ", g_algo.shortest_path(2, 8))
    g_algo.plot_graph()
 ```
#### output
 ```output
Graph: |V|=40 , |E|=102
connected components:  [[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39]]
connected component with id 6:  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39]
shortest path and distance from 2 to 8:  (7.06853861397339, [2, 30, 31, 32, 7, 8])
 ```
#### plot:
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/plot_example.jpg)
