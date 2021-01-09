# Comparison
## Speed test
the same graph is ran on 3 different implementations:
1. our implementation in python
2. python using networkX
3. java from our another project

on the following graphs:
1. G_10_80_0.json
2. G_100_800_0.json
3. G_1000_8000_0.json
4. G_10000_80000_0.json
5. G_20000_160000_0.json
6. G_30000_240000_0.json
>  all of them in data directory
#### the computer is i7-3610QM 4-core 8-thread 12gb-ram
### first test - shortest path
the test made by averaging passes of random runs (10 times)
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/shortest_path.png)

### second test - connected components
the test made by averaging passes of runs(10 times)

![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/connected.png)

### third test - connected component with id
the test made by averaging passes of random runs(10 times)
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/connected_id.png)

#### all of the above measure time with the class default_timer

***

# Comparison of correctness
(3 first tests- all of the can run from the tests files)
## java
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/test_java.jpg)

## python and networx
![](https://github.com/ishay320/OOP-Ex3/blob/main/wiki/test_us_networkx.jpg)