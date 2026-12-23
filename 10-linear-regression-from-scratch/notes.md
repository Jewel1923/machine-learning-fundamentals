# Module 10 · Linear Regression from Scratch: My Notes

## Useful resource

- **[Interactive linear regression visualizer](https://www.interactive-ml.com/linear-regression.html)**: drag the line, change the weight and bias, and watch the cost update live. Seeing it move makes the notebook's math easier to understand.

## Key ideas from this module

- **Model:** f(x) = w·x + b, where *w* (weight) sets the slope and *b* (bias) sets where the line crosses the y-axis.
- **Cost function (MSE):** the average squared gap between the predictions and the real values. Dividing by 2m instead of m only makes the derivative tidier; the best line stays the same.
- **Cost curve:** plotting the cost against *w* gives a U-shaped (convex) curve, and the best *w* is at the bottom.
- **Gradient descent:** start somewhere and repeatedly step downhill:
  - w = w − α · ∂J/∂w
  - b = b − α · ∂J/∂b
  
  The learning rate **α** sets the step size: too large overshoots the minimum, too small takes forever.
- **Convergence:** as training goes on, the gradients shrink toward 0. That's how you know the algorithm has reached the minimum.
