### Summary
- **AlcubierreComoving.py** defines the Alcubierre metric using a shape function and constructs the metric tensor in a comoving frame.
- **getEnergyTensor.py** takes the metric tensor and computes the corresponding stress-energy tensor.
- These two scripts can be integrated to define a specific spacetime metric and analyze its physical properties by computing the stress-energy tensor.

### Overview of `AlcubierreComoving.py`
This script defines the Alcubierre metric in a Galilean comoving frame, using a shape function to describe the warp bubble. The metric is constructed in a 3+1 formalism and can be used as input to compute the stress-energy tensor using `getEnergyTensor`.

### Key Functions and Components

#### `shapeFunction_Alcubierre`
```python
def shapeFunction_Alcubierre(r, R, sigma):
    return tf.exp(-((r - R) / sigma) ** 2)
```
- **Purpose**: Defines the shape function for the Alcubierre metric, which determines the warp bubble's profile.
- **Parameters**:
  - `r`: Radius from the center of the bubble.
  - `R`: Characteristic radius of the bubble.
  - `sigma`: Width of the transition region of the bubble.

#### `metricGet_AlcubierreComoving`
```python
def metricGet_AlcubierreComoving(gridSize, worldCenter, v, R, sigma, gridScale):
    # Handle default input arguments
    if len(gridScale) < 4:
        gridScale += [1] * (4 - len(gridScale))

    # Check if gridSize in time is 1 and raise error if not
    if gridSize[0] > 1:
        raise ValueError('The time grid is greater than 1, only a size of 1 can be used in comoving')

    # Assign parameters to metric struct
    metric = {}
    metric['params'] = {
        'gridSize': gridSize,
        'worldCenter': worldCenter,
        'velocity': v,
        'R': R,
        'sigma': sigma
    }

    # Assign quantities to metric struct
    metric['type'] = "metric"
    metric['name'] = 'Alcubierre Comoving'
    metric['scaling'] = gridScale
    metric['coords'] = "cartesian"
    metric['index'] = "covariant"
    metric['date'] = tf.strings.format("{}", tf.date)

    # Declare a Minkowski space
    alpha, beta, gamma = setMinkowskiThreePlusOne(gridSize)

    # Add the Alcubierre modification
    t = 0  # only one timeslice is used
    for i in range(gridSize[1]):
        for j in range(gridSize[2]):
            for k in range(gridSize[3]):
                x = (i + 1) * gridScale[1] - worldCenter[1]
                y = (j + 1) * gridScale[2] - worldCenter[2]
                z = (k + 1) * gridScale[3] - worldCenter[3]
                r = tf.sqrt(tf.pow(x, 2) + tf.pow(y, 2) + tf.pow(z, 2))
                fs = shapeFunction_Alcubierre(r, R, sigma)
                beta[0][t, i, j, k] = v * (1 - fs)

    metric['tensor'] = threePlusOneBuilder(alpha, beta, gamma)

    return metric
```
- **Purpose**: Constructs the Alcubierre metric tensor in a Galilean comoving frame.
- **Parameters**:
  - `gridSize`: Size of the grid.
  - `worldCenter`: Center of the grid in the world coordinates.
  - `v`: Velocity of the bubble.
  - `R`: Characteristic radius of the bubble.
  - `sigma`: Width of the bubble's transition region.
  - `gridScale`: Scaling of the grid.

### Integration with `getEnergyTensor.py`
To understand how these two scripts work together, let's look at a hypothetical workflow where the metric defined by `metricGet_AlcubierreComoving` is passed to `getEnergyTensor` to compute the stress-energy tensor.

### Example Workflow

#### Step 1: Define the Alcubierre Metric
```python
from AlcubierreComoving import metricGet_AlcubierreComoving

# Define parameters for the Alcubierre metric
gridSize = [1, 100, 100, 100]
worldCenter = [0, 0, 0]
v = 0.5
R = 10
sigma = 2
gridScale = [1, 0.1, 0.1, 0.1]

# Get the Alcubierre metric
metric = metricGet_AlcubierreComoving(gridSize, worldCenter, v, R, sigma, gridScale)
```

#### Step 2: Compute the Stress-Energy Tensor
```python
from getEnergyTensor import getEnergyTensor

# Compute the stress-energy tensor from the Alcubierre metric
energy_tensor = getEnergyTensor(metric, tryGPU=False, diffOrder='fourth')

# Print the resulting stress-energy tensor
print(energy_tensor)
```



