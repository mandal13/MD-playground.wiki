# Tutorials

## Tutorial 1: Adding a New Potential
Step-by-step guide to adding a custom potential energy function.

1. Modify `potentials_and_forces.py`:
   ```python
   class CustomPotential:
       def potential(self, positions):
           return some_function_of_positions(positions)

       def force(self, positions):
           return -np.gradient(self.potential(positions))
```