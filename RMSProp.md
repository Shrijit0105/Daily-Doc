# RMSProp: Adaptive Learning Rate Optimization

## 1. Introduction

RMSProp (Root Mean Square Propagation) is an adaptive learning-rate optimization algorithm used to train machine learning and deep learning models.

It was introduced to address some limitations of traditional gradient descent, particularly when gradients have significantly different magnitudes or change frequently during training.

RMSProp adjusts the effective learning rate of each model parameter using a moving average of squared gradients.

**Core idea:**

Instead of applying the same learning rate to every parameter at every iteration, RMSProp scales each parameter's update according to the recent magnitude of its gradients.

## 2. Why Do We Need RMSProp?

Consider a neural network with multiple parameters.

During training:
- Some parameters may receive consistently large gradients.
- Other parameters may receive very small gradients.
- Gradient magnitudes may change over time.
- A fixed learning rate may cause unstable or slow updates.

Traditional Gradient Descent uses:

\[
\theta_{t+1}=\theta_t-\eta g_t
\]

Where:

- \(\theta_t\): Current parameter.
- \(\eta\): Learning rate.
- \(g_t\): Gradient at iteration \(t\).

The problem is that the same learning rate is applied regardless of the recent gradient history.

RMSProp attempts to solve this problem by adapting the effective learning rate for each parameter.

## 3. Mathematical Foundation of RMSProp

RMSProp maintains an exponentially weighted moving average of squared gradients.

### Step 1: Calculate the Gradient

First, calculate the gradient of the loss function.

\[
g_t=\nabla_\theta L(\theta_t)
\]

### Step 2: Calculate the Moving Average of Squared Gradients

\[
v_t=\beta v_{t-1}+(1-\beta)g_t^2
\]

Where:

- \(v_t\): Moving average of squared gradients.
- \(\beta\): Decay factor.
- \(g_t\): Current gradient.
- \(v_{t-1}\): Previous moving average.

A common default value is:

\[
\beta=0.9
\]

The decay factor controls how much influence previous gradients have on the moving average.

### Step 3: Calculate the Parameter Update

\[
\theta_{t+1}=
\theta_t-\frac{\eta}{\sqrt{v_t}+\epsilon}g_t
\]

Where:

- \(\eta\): Base learning rate.
- \(v_t\): Moving average of squared gradients.
- \(\epsilon\): Small positive value used for numerical stability.

A commonly used default is:

\[
\epsilon=10^{-8}
\]

The denominator scales the gradient before updating the parameter.

## 4. Understanding the Intuition

Suppose a parameter repeatedly receives large gradients.

Its moving average of squared gradients increases.

As a result:

\[
\frac{\eta}{\sqrt{v_t}+\epsilon}
\]

becomes smaller.

This reduces the effective learning rate for that parameter.

Now consider a parameter receiving relatively small gradients. Its moving average may remain smaller, allowing a comparatively larger effective learning rate.

Therefore:

- Large recent gradients generally lead to smaller updates.
- Small recent gradients generally lead to comparatively larger updates.

This allows RMSProp to adapt its updates to the behaviour of individual parameters.

## 5. Numerical Example

Consider a single parameter:

\[
\theta_0=5
\]

Assume:

\[
\eta=0.1
\]

\[
\beta=0.9
\]

\[
\epsilon=0.000001
\]

\[
v_0=0
\]

Suppose the gradient at the first iteration is:

\[
g_1=2
\]

### Step 1: Calculate the moving average

\[
v_1=0.9(0)+0.1(2^2)
\]

\[
v_1=0.4
\]

### Step 2: Calculate the denominator

\[
\sqrt{v_1}+\epsilon
\]

\[
=\sqrt{0.4}+0.000001
\]

\[
\approx0.632456
\]

### Step 3: Calculate the parameter update

\[
\theta_1=
5-\frac{0.1}{0.632456}\times2
\]

\[
\theta_1\approx4.68377
\]

The parameter changes from 5 to approximately 4.68377.

The effective learning rate was adjusted using the squared-gradient history.

## 6. RMSProp Algorithm

The complete algorithm follows these steps:

1. Initialize model parameters.
2. Initialize the moving average of squared gradients to zero.
3. Calculate the loss.
4. Calculate gradients using backpropagation.
5. Update the moving average of squared gradients.
6. Calculate the adaptive parameter update.
7. Update the model parameters.
8. Repeat until the model converges or the training limit is reached.

## 7. Python Implementation from Scratch

The following example implements RMSProp for a simple one-dimensional quadratic loss function.

We want to minimize:

\[
L(\theta)=(\theta-3)^2
\]

Its derivative is:

\[
\frac{dL}{d\theta}=2(\theta-3)
\]

### Code

```python
theta = 10.0

learning_rate = 0.1
beta = 0.9
epsilon = 1e-8

squared_gradient_avg = 0.0

for step in range(1, 101):

    # Calculate gradient
    gradient = 2 * (theta - 3)

    # Update moving average of squared gradients
    squared_gradient_avg = (
        beta * squared_gradient_avg
        + (1 - beta) * gradient**2
    )

    # Calculate RMSProp update
    theta -= (
        learning_rate * gradient
        / (squared_gradient_avg**0.5 + epsilon)
    )

    if step % 10 == 0:
        loss = (theta - 3)**2

        print(
            f"Step: {step}, "
            f"Theta: {theta:.6f}, "
            f"Loss: {loss:.8f}"
        )
```

The parameter should move towards 3, the minimum of the loss function.

## 8. RMSProp Using PyTorch

In real-world deep learning projects, RMSProp is commonly used through machine-learning frameworks.

```python
import torch
import torch.nn as nn

model = nn.Linear(10, 1)

criterion = nn.MSELoss()

optimizer = torch.optim.RMSprop(
    model.parameters(),
    lr=0.001,
    alpha=0.99,
    eps=1e-8
)

inputs = torch.randn(32, 10)
targets = torch.randn(32, 1)

# Forward propagation
outputs = model(inputs)

# Calculate loss
loss = criterion(outputs, targets)

# Clear previous gradients
optimizer.zero_grad()

# Backpropagation
loss.backward()

# Update parameters
optimizer.step()
```

Important PyTorch parameters:

| Parameter | Purpose |
|---|---|
| `lr` | Learning rate |
| `alpha` | Decay factor for squared-gradient average |
| `eps` | Numerical stability constant |
| `weight_decay` | Regularization through weight decay |
| `momentum` | Optional momentum component |

Note: PyTorch uses `alpha` for the decay factor that is commonly represented by \(\beta\) in mathematical explanations.

## 9. RMSProp vs Other Optimizers

| Optimizer | Main Idea | Adaptive Learning Rate? |
|---|---|---|
| Gradient Descent | Uses the current gradient | No |
| Momentum | Uses a moving average of gradients | No, not by itself |
| AdaGrad | Accumulates squared gradients | Yes |
| RMSProp | Uses an exponentially weighted average of squared gradients | Yes |
| Adam | Combines first and second moment estimates | Yes |

### RMSProp vs AdaGrad

AdaGrad accumulates squared gradients over the entire training history.

This can cause its effective learning rate to become extremely small over time.

RMSProp uses an exponentially weighted moving average instead, giving more importance to recent gradients.

### RMSProp vs Adam

Adam combines:

- First moment: Moving average of gradients.
- Second moment: Moving average of squared gradients.

RMSProp primarily uses the second moment.

Adam also includes bias correction for its moment estimates.

## 10. Advantages and Limitations

### Advantages

- Adapts learning rates for individual parameters.
- Helps handle varying gradient magnitudes.
- Often performs well in recurrent neural networks.
- Avoids the continuously shrinking learning-rate problem of AdaGrad.
- Relatively straightforward to implement.

### Limitations

- Requires hyperparameter tuning.
- Does not guarantee convergence to a global minimum.
- Can still struggle with poor learning-rate choices.
- Does not automatically solve overfitting.
- Its performance depends on the model, dataset and optimization problem.

## 11. Practical Applications

RMSProp can be used in:

- Neural network training.
- Deep learning.
- Recurrent neural networks.
- Time-series prediction.
- Sequence modelling.
- Image classification.
- Other non-convex optimization problems.

It is one of several optimizers worth understanding before experimenting with more advanced optimization techniques.

## 12. Key Takeaways

1. RMSProp is an adaptive optimization algorithm.
2. It maintains an exponentially weighted average of squared gradients.
3. It adjusts the effective learning rate for each parameter.
4. It helps prevent the effective learning rate from shrinking continuously as it can with AdaGrad.
5. It is commonly available in frameworks such as PyTorch and TensorFlow.

**Remember:**

RMSProp does not simply make the learning rate smaller. It adjusts the effective learning rate according to the recent gradient history of each parameter.

## 13. Knowledge Check

1. Why was RMSProp introduced?
2. What is the purpose of the decay factor?
3. Why does RMSProp calculate squared gradients?
4. What happens when the moving average of squared gradients becomes large?
5. How does RMSProp differ from AdaGrad?
6. What is the role of epsilon?
7. Why is Adam considered related to RMSProp?

### Practical Challenge

Modify the Python implementation to:

- Start with a different initial parameter.
- Experiment with learning rates of 0.01, 0.1 and 0.5.
- Experiment with decay factors of 0.9 and 0.99.
- Record how quickly the parameter approaches 3.
- Plot the loss against the number of iterations.

Try to explain the results instead of simply observing which number looks best.

---

## Further Learning

- [Original RMSProp lecture by Geoffrey Hinton](https://www.cs.toronto.edu/~tijmen/csc321/slides/lecture_slides_lec6.pdf)
- [PyTorch RMSprop Documentation](https://docs.pytorch.org/docs/stable/generated/torch.optim.RMSprop.html)
- [Deep Learning Book: Optimization for Training Deep Models](https://www.deeplearningbook.org/contents/optimization.html)
