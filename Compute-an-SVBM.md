The SVBM is an algorithm developed by Pierre Latouche.
You can find his paper here.

For example, you want to study an HofWig network.<br>
## Generate your network
Let's generate it.
```python
net = HofWig_SBM(200,4)
```

To see your network you can plot it.
```python
net.plot()
```
With the HofWig_SBM, the matrix of adjacency is already split between classes.<br>
So you can easily see the classes within the plot.

## Analyse it with SVBM
First load the SVBM with your network
```python
s = SVBM(net)
```

Then run the SVBM for a range of number of classes.
```python
s.run(Q_min = 2, Q_max = 8)
```
With more than 500 persons this can take a while.<br>

To choose the best Q, plot the Llbm criteria.<br>
```python
s.plot_lower_bound()
```

The model is generated so you can see that the best Q is 4.<br>
You can now plot the matrix of adjajency split within 4 category.<br>
```python
q = 4
s.plot_matrix(q)
```

To have specific info.<br>
```python
infos = s.get(4)
infos["alpha"]
infos["pi"]
```


