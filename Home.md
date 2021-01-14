Welcome to the EX3 wiki!
The three main algorithms we used:
* shortest_path
* connected_component for a specific node
* connected_components - all the SCC in the graph
The algorithms in this project return the same result as the algorithms by networkx library


|	|graph 1|	graph 2|	graph 3|	graph 4|	graph 5|	graph 6|
|---|---|---|---|---|---|---|
|time for our SCCs|	0.0005413|	0.00747|	0.5215144|	88.3558539|	755.7723665|	1044.434346|
|time for networkx SCCs|	7.15E-05|	0.00055|	0.006948899|	0.07604419|	0.17883789|	0.67260043|
|time for our SCC|	0.000224|	0.003263|	0.21105179|	14.71863422|	58.9559504|	92.33244|
|time for our shortest path|	0.0004366|	0.003469769|	0.0502527|	0.61245769|	1.33807979|	2.346|
|time for networkx shortest path|	3.48E-05|	0.00024639|	0.0036285|	0.0852145|	0.2079297|	4.00E-07|


![1](https://user-images.githubusercontent.com/61798552/104633001-33971a80-56a7-11eb-918d-da366bac870b.png)
![2](https://user-images.githubusercontent.com/61798552/104633006-3560de00-56a7-11eb-9d23-5a8043a2b69b.png)
![3](https://user-images.githubusercontent.com/61798552/104633014-36920b00-56a7-11eb-8a24-e85c61e62660.png)