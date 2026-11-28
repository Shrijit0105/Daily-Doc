# Gradient Descent and Its Application to a 1D Quadratic Function

## 1. Introduction

In Machine Learning, we often build models that make predictions. However, making predictions is only one part of the process. We also need a way to improve the model by reducing its errors.

This is where optimisation algorithms become important.

One of the most commonly used optimisation algorithms is **Gradient Descent**.

Gradient Descent helps us find the minimum value of a function by repeatedly updating its input in a direction that reduces the function's output.

In this document, I will explore:

- What gradient descent actually means.
- How derivatives help us find the direction of improvement.
- What a learning rate is.
- How to solve a one-dimensional quadratic optimisation problem.
- How to implement gradient descent using Python and NumPy.

## 2. What Is Optimisation?

Optimisation is the process of finding the best possible value of something under given conditions.

In mathematics, this often means finding the maximum or minimum value of a function.

For example, consider:

\[
f(x)=x^2
\]

The graph of this function is a parabola.

Its minimum value occurs at:

\[
x=0
\]

At this point:

\[
f(0)=0
\]

The objective of an optimisation algorithm is to find this minimum.

For simple functions, we can solve the problem directly using mathematics. However, real machine learning models can involve thousands or millions of parameters, making direct optimisation much more difficult.

Gradient Descent provides an iterative approach to solving such problems.

## 3. What Is Gradient Descent?

Gradient Descent is an optimisation algorithm that repeatedly updates a variable to move towards a minimum of a function.

It uses the derivative of the function to determine which direction should reduce its value.

Think about standing on a hill and trying to reach the lowest point.

You can look at the slope beneath your feet:

- If the slope is positive, moving towards smaller x-values reduces the function.
- If the slope is negative, moving towards larger x-values reduces the function.
- If the slope is zero, you have reached a stationary point.

Gradient Descent uses this information to decide how to update the variable.

The important idea is that we do not need to know the minimum in advance. We repeatedly calculate the slope and adjust our position.

## 4. Understanding the Derivative

Before implementing gradient descent, we need to understand derivatives.

A derivative tells us how quickly a function changes with respect to its input.

For a function:

\[
f(x)=x^2
\]

Its derivative is:

\[
f'(x)=2x
\]

Let's examine a few values.

| x | f(x) | f'(x) |
|---:|---:|---:|
| -3 | 9 | -6 |
| -2 | 4 | -4 |
| -1 | 1 | -2 |
| 0 | 0 | 0 |
| 1 | 1 | 2 |
| 2 | 4 | 4 |
| 3 | 9 | 6 |

Notice that:

- When x is negative, the derivative is negative.
- When x is positive, the derivative is positive.
- At x = 0, the derivative is zero.

The derivative tells us the direction in which the function is increasing or decreasing.

This information is what allows gradient descent to move towards a minimum.

## 5. The Gradient Descent Formula

The basic update rule is:

\[
x_{\text{new}}=x_{\text{old}}-\alpha f'(x_{\text{old}})
\]

Let's understand each term.

| Symbol | Meaning |
|---|---|
| \(x_{\text{old}}\) | Current position |
| \(x_{\text{new}}\) | Updated position |
| \(\alpha\) | Learning rate |
| \(f'(x)\) | Derivative of the function |

The learning rate controls how large each update will be.

The derivative tells us the direction and magnitude of the slope.

We subtract the derivative because we want to move towards a lower function value.

## 6. Understanding the Learning Rate

The learning rate is one of the most important parameters in gradient descent.

It determines how much we change our current value during each iteration.

Consider these situations:

**Learning rate too small**

The algorithm takes very small steps and may require many iterations to reach the minimum.

**Learning rate too large**

The algorithm may overshoot the minimum and move back and forth instead of converging.

**Learning rate appropriately chosen**

The algorithm gradually moves towards the minimum.

For example, a learning rate of 0.1 means that we multiply the derivative by 0.1 before subtracting it from the current value.

The learning rate is not necessarily the same for every problem. Choosing it appropriately is an important part of optimisation.

## 7. Applying Gradient Descent to a 1D Quadratic Function

Now let's solve an actual numerical problem.

Consider the following quadratic function:

\[
f(x)=x^2-4x+5
\]

Our objective is to find the value of x that minimises this function.

### Step 1: Understand the function

We can rewrite the function by completing the square:

\[
f(x)=(x-2)^2+1
\]

Since a squared value cannot be negative, its minimum occurs when:

\[
x-2=0
\]

Therefore:

\[
x=2
\]

Substituting this value:

\[
f(2)=2^2-4(2)+5
\]

\[
=4-8+5
\]

\[
\boxed{f(2)=1}
\]

So, the actual minimum is at x = 2, where the function value is 1.

We already know the answer mathematically. Now let's see whether gradient descent can approach the same result without directly using the minimum.

### Step 2: Calculate the derivative

Our original function is:

\[
f(x)=x^2-4x+5
\]

Differentiating with respect to x:

\[
f'(x)=2x-4
\]

This derivative tells us the slope at any given position.

### Step 3: Set the learning rate

Let's choose:

\[
\alpha=0.1
\]

We will start from:

\[
x_0=0
\]

Our gradient descent update rule becomes:

\[
x_{\text{new}}=x_{\text{old}}-0.1(2x_{\text{old}}-4)
\]

We will repeatedly apply this formula.

### Step 4: First iteration

Our starting value is:

\[
x_0=0
\]

Calculate the derivative:

\[
f'(0)=2(0)-4=-4
\]

Apply the update formula:

\[
x_1=0-0.1(-4)
\]

\[
\boxed{x_1=0.4}
\]

Our new position is 0.4.

Notice that the value increased because the derivative was negative. Moving towards a larger x-value reduces the function.

### Step 5: Second iteration

Our current value is:

\[
x_1=0.4
\]

Calculate the derivative:

\[
f'(0.4)=2(0.4)-4
\]

\[
=0.8-4=-3.2
\]

Update the value:

\[
x_2=0.4-0.1(-3.2)
\]

\[
\boxed{x_2=0.72}
\]

The algorithm has moved closer to x = 2.

### Step 6: Third iteration

Current value:

\[
x_2=0.72
\]

Calculate the derivative:

\[
f'(0.72)=2(0.72)-4
\]

\[
=1.44-4=-2.56
\]

Update:

\[
x_3=0.72-0.1(-2.56)
\]

\[
\boxed{x_3=0.976}
\]

Again, the algorithm moves closer to the minimum.

## 8. Observing the Iterations

Let's continue the process and observe how the value changes.

| Iteration | Current x | Derivative | Updated x |
|---:|---:|---:|---:|
| 0 | 0.0000 | -4.0000 | 0.4000 |
| 1 | 0.4000 | -3.2000 | 0.7200 |
| 2 | 0.7200 | -2.5600 | 0.9760 |
| 3 | 0.9760 | -2.0480 | 1.1808 |
| 4 | 1.1808 | -1.6384 | 1.3446 |
| 5 | 1.3446 | -1.3107 | 1.4757 |
| 6 | 1.4757 | -1.0486 | 1.5806 |
| 7 | 1.5806 | -0.8389 | 1.6645 |
| 8 | 1.6645 | -0.6711 | 1.7316 |
| 9 | 1.7316 | -0.5369 | 1.7853 |

We can observe that the updated value gradually approaches 2.

The derivative also gets closer to zero.

This indicates that the algorithm is approaching the minimum.

## 9. Why Does Gradient Descent Move Towards the Minimum?

Let's understand what happens mathematically.

Our function is:

\[
f(x)=x^2-4x+5
\]

Its derivative is:

\[
f'(x)=2x-4
\]

When x is less than 2, the derivative is negative.

Subtracting a negative value increases x.

When x is greater than 2, the derivative is positive.

Subtracting a positive value decreases x.

At x = 2:

\[
f'(2)=2(2)-4=0
\]

The derivative becomes zero.

Therefore, the update no longer changes x.

This is why gradient descent moves towards the minimum in this particular example.

## 10. Implementing Gradient Descent Using Python

Now let's convert the mathematical process into code.

```python
def function(x):
    return x**2 - 4*x + 5


def derivative(x):
    return 2*x - 4


learning_rate = 0.1
x = 0.0
iterations = 10

for i in range(iterations):
    gradient = derivative(x)

    new_x = x - learning_rate * gradient

    print(
        f"Iteration {i + 1}: "
        f"x = {new_x:.6f}, "
        f"f(x) = {function(new_x):.6f}"
    )

    x = new_x

print("\nFinal result:")
print("Minimum x:", x)
print("Function value:", function(x))
```

### What is happening in this program?

1. `function(x)` calculates the value of the quadratic function.
2. `derivative(x)` calculates its slope.
3. `learning_rate` controls the size of each update.
4. `x` stores our current position.
5. The loop repeatedly calculates the gradient and updates x.
6. After the iterations, we display the final approximation.

The program does not directly calculate x = 2. It approaches that value through repeated updates.

## 11. Implementing Gradient Descent Using NumPy

NumPy is particularly useful when working with numerical computations and machine learning.

We can implement the same algorithm using NumPy.

```python
import numpy as np

def function(x):
    return x**2 - 4*x + 5


def derivative(x):
    return 2*x - 4


learning_rate = 0.1
x = np.array(0.0)

for i in range(10):
    gradient = derivative(x)

    x = x - learning_rate * gradient

    print(
        f"Iteration {i + 1}: "
        f"x = {x:.6f}, "
        f"f(x) = {function(x):.6f}"
    )

print("\nFinal minimum approximation:", x)
```

For this particular one-dimensional problem, NumPy is not strictly necessary. However, this implementation helps establish the mathematical operations we will later use with arrays and multiple parameters.

## 12. When Should Gradient Descent Stop?

In our examples, we used a fixed number of iterations.

However, in practical optimisation problems, we often use a stopping condition.

One approach is to stop when the absolute value of the gradient becomes sufficiently small.

For example:

\[
|f'(x)|<0.0001
\]

This means the slope is very close to zero.

We can implement this idea in Python:

```python
learning_rate = 0.1
x = 0.0
tolerance = 0.0001
max_iterations = 1000

for i in range(max_iterations):

    gradient = 2*x - 4

    if abs(gradient) < tolerance:
        break

    x = x - learning_rate * gradient

print("Minimum approximation:", x)
print("Iterations:", i)
```

A small gradient is a useful stopping condition for this convex quadratic problem.

However, in more complicated functions, a zero or near-zero gradient does not necessarily mean we have found a global minimum.

## 13. Important Observations

After solving this problem, a few things become clear:

1. The derivative tells us the slope of the function.
2. The learning rate controls the size of each update.
3. Gradient descent repeatedly updates the input.
4. The algorithm does not need to know the minimum beforehand.
5. A suitable learning rate is necessary for convergence.
6. The derivative approaches zero as we approach a stationary point.

For this particular quadratic function, the minimum is unique, so gradient descent can approach the global minimum with a suitable learning rate.

This is not guaranteed for every possible function.

## 14. Connection With Machine Learning

Gradient descent becomes especially important when we move from simple mathematical functions to machine learning models.

Consider a model that makes predictions.

The model compares its predictions with the actual answers and calculates a loss value.

The objective is to minimise that loss.

Gradient descent helps update the model's parameters so that the loss gradually decreases.

The basic process looks like this:

```text
Input Data
    |
    v
Machine Learning Model
    |
    v
Predictions
    |
    v
Calculate Loss
    |
    v
Calculate Gradients
    |
    v
Update Model Parameters
    |
    v
Repeat
```

In a real model, there may be thousands or millions of parameters instead of just one variable.

The same optimisation idea is extended using partial derivatives and gradients.

This is one of the mathematical foundations behind training many machine learning models and neural networks.

## 15. Practice Problems

Try solving these problems without immediately checking the code.

**Problem 1:**

Given:

\[
f(x)=x^2
\]

Find its derivative.

**Problem 2:**

If the current value is x = 3 and the derivative is 6, calculate the updated value using a learning rate of 0.1.

**Problem 3:**

For the function:

\[
f(x)=x^2-6x+10
\]

Find:

- Its derivative.
- The value of x at its minimum.
- The minimum function value.

**Problem 4:**

What happens if the learning rate is too large?

**Problem 5:**

Why do we subtract the derivative instead of adding it in gradient descent?

**Problem 6:**

Implement gradient descent for:

\[
f(x)=(x-5)^2
\]

Start from x = 0 and use a learning rate of 0.1.

Try to reach an approximation of the minimum.

## 16. What I Learned

The most important thing I understood from this exercise is that gradient descent is based on a fairly simple mathematical idea.

Instead of directly searching for the minimum, we use the derivative to understand how the function changes and repeatedly update our current position.

The learning rate controls how much we move, while the derivative tells us which direction to move in.

The one-dimensional quadratic example helped me connect differentiation, optimisation, numerical calculations, and Python implementation.

This is an important foundation before studying gradient descent in machine learning, where we optimise multiple model parameters using gradients.

**Next learning target:** Understand partial derivatives and extend gradient descent from one variable to two variables.
