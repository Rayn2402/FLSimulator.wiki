## LearningModels.GDRegressor

Linear regression model that proceeds to sequential learning via gradient descent.  
The model can be found in _Bishop, Pattern Recognition and Machine Learning, p.138-147_.

![GDReg]

### Constructor
```
GDRegressor(phi, eta0=1, learning_rate='adaptive')
```
- **phi** : basis function applied to input original features vectors.
- **eta0** : initial learning rate value at the start of the training.
- **learning_rate**: learning rate schedule ('constant', 'adaptive' or 'invscaling').

### Public methods

1. [train](#train)
2. [reset_weights](#reset_weights)
3. [loss](#loss)
4. [copy](#copy)
5. [predict](#predict)
6. [plot_model](#plot_model)

```diff
!Note that L is the original number of features and M is the number of features after transformation with phi.
```

#### <ins>train</ins>
```
train(self, X, t, nb_epoch, minibatch_size=1, weight_init=None)
```
Trains the linear regressor according to the observations in the dataset X and their respective targets in t.  
The weights are updated using least-mean-squares (LMS) algorithm.

![lms]

- **X**: N x L numpy array with training observations.
- **t**: N x 1 numpy array with training labels.
- **minibatch_size**: size of minibatches used is gradient descent.
- **weight_init**: starting point of SGD in weight space, if weight_init=None, each of them are sampled from a standard normal distribution. 
- **return**: updated weight vector (M x 1 numpy array).

#### <ins>reset_weights</ins>

```
reset_weights()
```

Resets the weights of the model randomly by sampling each of them from a standard normal distribution.

#### <ins>loss</ins>
 
```
loss(X, t, return_predictions=False)
```
Computes the least square loss associated with our current model according to the observations in X and their respective labels in t.

- **X**: N x L numpy array with training observations.
- **t**: N x 1 numpy array with training labels.
- **return_predictions**: bool that indicates if the numpy array of predictions is returned.
- **returns**: loss (float), predictions (numpy array).

#### <ins>copy</ins>

```
copy()
````
Creates a deep copy of the linear regression model.


#### <ins>predict</ins>

```
predict(x)
```
Predicts the label for an input x.

- **x**: 1 x L numpy array.
- **return**: predicted label (float).

#### <ins>plot_model</ins>

```
plot_model(X, t, title=None, save=False, save_path='', filename='model', save_format='.pdf')
```
Plots the prediction curve of our model (only available with 1-D feature space).

- **X**: N x 1 numpy array with training observations.
- **t**: N x 1 numpy array with training labels
- **title**: title of the figure
- **save**: bool indicating if we want to save picture or not
- **save_path**: path indicating where we save the file if it is saved
- **filename**: name of the file if it is saved
- **save_format**: saving format

[GDReg]: http://chart.apis.google.com/chart?cht=tx&chl=f_{\mathbf{w}}(\mathbf{x})=\mathbf{w}^{t}\phi(\mathbf{x})
[lms]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{w}^{(k%2B1)}=\mathbf{w}^{(k)}-\eta(t_n-f_{\mathbf{w}}(\mathbf{x}_n))\phi(\mathbf{x}_n)