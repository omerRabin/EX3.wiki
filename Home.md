Welcome to the EX3 wiki!
The three main algorithm functions we have created:
* shortest_path
* connected_component for a specific node
* connected_components - all the SCC in the graph.\
Our project structure is:
node + edgeData -> DiGraph -> GraphAlgo
in Graph algo we implemented Shortest path function that find the shortest path between two node in the graph.\
SCC that return a list of the strongest connection component that node is exist, and SCC's return all the SCC's in the graph.
We used dijkstra algorithm to implement shortest path and DFS to implement SCC and SCC's.(The explantaion on the algorithms exist in the readme).
The algorithms in this project return the same result as the algorithms by networkx library


|	|graph 1|	graph 2|	graph 3|	graph 4|	graph 5|	graph 6|
|---|---|---|---|---|---|---|
|time for our SCCs|	0.0005413|	0.00747|	0.5215144|	88.3558539|	755.7723665|	1044.434346|
|time for networkx SCCs|	7.15E-05|	0.00055|	0.006948899|	0.07604419|	0.17883789|	0.67260043|
|time for our SCC|	0.000224|	0.003263|	0.21105179|	14.71863422|	58.9559504|	92.33244|
|time for our shortest path|	0.0004366|	0.003469769|	0.0502527|	0.61245769|	1.33807979|	2.346|
|time for networkx shortest path|	3.48E-05|	0.00024639|	0.0036285|	0.0852145|	0.2079297|	4.00E-07|
java time for SCCs|	9.00E-05|	7.30E-04|	0.00389|	0.002802|	0.004876|	0.008307|
java time for SCC|	2.50E-04|	0.0011|	0.00659|	0.03406|	0.05705|	0.08366|
java time for shortest path|	1.80E-04|	0.0011|	0.00754|	0.72637|	2.3081|	4.9555|


# Here is the comparation with Java
![1](https://user-images.githubusercontent.com/61798552/104633001-33971a80-56a7-11eb-918d-da366bac870b.png)
![2](https://user-images.githubusercontent.com/61798552/104633006-3560de00-56a7-11eb-9d23-5a8043a2b69b.png)
![3](https://user-images.githubusercontent.com/61798552/104633014-36920b00-56a7-11eb-8a24-e85c61e62660.png)
# computer Details:
i5 (gen 10-Intel)
8 GB RAM
64 bit
4 proccesors
