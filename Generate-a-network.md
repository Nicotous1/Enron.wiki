# Load or generate your network

A SBM network class load or generate your adjacency matrix.
There are four types of network :
* Raw_SBM
* CSV_SBM
* HofWig_SBM
* Hub_SBM

## Load your network
### Raw_SBM
The simplest class of all. Just give it your adjacency matrix (X) :<br>
```python
network = Raw_SBM(X)
```
All others classes inherit Raw_SBM methods.

### CSV_SBM
This class is just an helper if you want to load a adjacency matrix stored in a csv file.<br>
```python
path_file = "adjacency_matrix.csv" #The path of your file
network = CSV_SBM(path_file)
```
## Generate your network
This classes inherit Raw_SBM.
### HofWig_SBM
This class generate an Hofman and Wiggins (2008) network.
It takes 4 parameters :
* n = number of persons
* Q = number of class
* alpha = proportion of people in each class = [float]*4
* p_epsilon = probability to connect to a foreign class
* p_lambda = probability to connect within a class

```python
n, Q = 100, 3
network = HofWig_SBM(n, Q, alpha = None, p_epsilon = 0.1, p_lambda = 0.9)
```

### Hub_SBM
This class inherit HofWig_SBM. It just add a class of hub individuals. This hubs connects to everyone with probability lambda.

```python
n, Q = 100, 3
network = Hub_SBM(n, Q, alpha = None, p_epsilon = 0.1, p_lambda = 0.9)
```


