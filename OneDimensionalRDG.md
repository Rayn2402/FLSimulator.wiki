## DataManagement.OneDimensionalRDG

**1D** Data Generator for linear regression problem. 

### How does it work?

#### Sampling of values 'x' associated to the independent variable  
Each observation's first coordinate is sampled from a Beta distribution which parameters _alpha_ (a) and _beta_ (b) are given by the user.

![](https://github.com/Rayn2402/FLSimulator/blob/master/Figures/beta_examples.png)

#### Creation of values 'y' dependent from 'x'
Each observation's second coordinate is first generated from a function _g_ and then added to a noise value _epsilon_ sampled from a 0-mean gaussian distribution with a standard deviation _sigma_ given by the user.

![noise]

**3** options of function _g_ are provided:

1. <u>Sinus</u>:    ![sinus]
2. <u>Tanh</u>:  ![tanh]
3. <u>Linear</u>: ![lin] where ![uniform]


### Constructor

```
OneDimensionalRDG(noise=0.10, a=1, b=1, label_function='linear')
```

- **noise**: standard deviation of the gaussian noise applied to the labels.
- **a**: alpha parameter of the beta distribution that generates the feature.
- **b**: beta parameter of the beta distribution that generates the feature.
- **label_function**: choice of function that generates label associated to each feature ('sin','tanh', 'linear').

### Public methods

1. [generate_data](#generate_data)
2. [plot_labels](#plot_labels)
3. [plot_feature_distribution](#plot_feature_distribution)
4. [distribution_and_labels](#distribution_and_labels)

#### <ins>generate_data</ins>
```
generate_data(N)
```
Generates features and noisy labels associated to them.

- **N**: number of data points needed.  
- **return**: N x 1 numpy array with features, N x 1 numpy array with labels.

#### <ins>plot_labels</ins>

```
plot_labels(X, t, add_ground_truth=False, save=False, save_path='', filename='labels', save_format='.eps')
```
Plots the data points (x_n, t_n)

- **X**: N x 1 numpy array.
- **t**: N x 1 numpy array.
- **add_ground_truth**: bool indicating if we should plot function used to generate labels.
- **save**: bool indicating if we want to save picture or not.
- **save_path**: path indicating where we save the file if it is saved.
- **filename**: name of the file if it is saved.
- **save_format**: saving format.

#### <ins>plot_feature_distribution</ins>

```
plot_feature_distribution(X, save=False, save_path='', filename='dist', save_format='.eps')
```
Shows a density histogram of the feature distribution X

- **X**: N x 1 numpy array.
- **save**: bool indicating if we want to save picture or not.
- **save_path**: path indicating where we save the file if it is saved.
- **filename**: name of the file if it is saved.
- **save_format**: saving format.

#### <ins>distribution_and_labels</ins>

```
distribution_and_labels(X, t, title=None, axes=None, save=False, save_path='', filename='dist_and_labels', save_format='.eps')
```
Plots a figure with both feature distribution and data points

- **X**: N x 1 numpy array.
- **t**: N x 1 numpy array.
- **title**: plot title.
- **axes**: pyplot axes.
- **save**: bool indicating if we want to save picture or not.
- **save_path**: path indicating where we save the file if it is saved.
- **filename**: name of the file if it is saved.
- **save_format**: saving format.

##### Example 1

```
DG = OneDimensionalRDG(noise=0.15, a=2, b=5, label_function='sin')
X, t = DG.generate_data(randint(50, 200))
DG.distribution_and_labels(X, t, title='Example 1')
```
![](https://github.com/Rayn2402/FLSimulator/blob/master/Figures/1D_RDG_ex1.png)

##### Example 2

```
# 1. Creation and visualization of federated databases

# 1.0 Activation of LaTeX for the figure
plt.rc('text', usetex=True)

# 1.1 Creation of axes showing data of each databases
fig, axes = plt.subplots(nrows=2, ncols=4, figsize=(8, 5), sharey='row', sharex='col')

# 1.2 Creation of nodes list
nodes = []

1.3 Creation of federated databases

alpha_beta = [(2,10), (5,5), (10,2)]
axes[0][0].set_ylabel('Labels')
axes[1][0].set_ylabel('Feature Distribution')

for i in range(3):
    
    DG = OneDimensionalRDG(noise=0.15, label_function='sin', a=alpha_beta[i][0], b=alpha_beta[i][1])
    X, t = DG.generate_data(randint(150, 250))
    DG.distribution_and_labels(X,t, title='Node '+ str(i), axes=[axes[0][i], axes[1][i]])
    nodes.append(Node(X, t))

# 1.4 Creation of the illustration showing if all data points were in the same centralized dataset
X_total, t_total = regroup_data_base(nodes)
OneDimensionalRDG.distribution_and_labels(X_total, t_total, title='Centralized', axes=[axes[0][3], axes[1][3]])

# 1.5 Visualization 
fig.tight_layout()
plt.show()
```

![](https://github.com/Rayn2402/FLSimulator/blob/master/Figures/1D_RDG_ex2.png)


[noise]: http://chart.apis.google.com/chart?cht=tx&chl=\epsilon\sim\mathcal{N}(0,\sigma)
[sinus]: http://chart.apis.google.com/chart?cht=tx&chl=g(x)=\sin(2x\pi)%2B\epsilon
[tanh]: http://chart.apis.google.com/chart?cht=tx&chl=g(x)=tanh(x\pi)%2B\epsilon
[lin]: http://chart.apis.google.com/chart?cht=tx&chl=g(x)=wx%2Bb%2B\epsilon
[uniform]: http://chart.apis.google.com/chart?cht=tx&chl=w,b\sim\mathcal{U}(0,5)

