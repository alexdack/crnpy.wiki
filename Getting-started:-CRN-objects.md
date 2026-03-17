This wiki page shows several examples of using the *CRN* class.

# Instantiating a CRN object
## CRN from_random
```python
import crnpy

crn = crnpy.create_crn(from_random={
    "number_of_species": 3,
    "number_of_reactions": 2,
    "reaction_molecularity_ratio": {0: 0, 1: 0, 2: 1},
    "product_molecularity_ratio": {0: 0, 1: 0, 2: 1}
})
```

## CRN from_arrays
```python
import crnpy

species =  np.array(['X_1', 'X_2', 'Y_1'])
reaction_rates = np.array([5.7, 10.3])
react_stoch = np.array([[1,0,1], [0,1,1]])
prod_stoch = np.array([[0,0,2], [0,0,1]])

crn = crnpy.create_crn(from_arrays={
    "species": species,
    "reaction_rates": reaction_rates,
    "reaction_stoichiometry": react_stoch,
    "product_stoichiometry":prod_stoch,
})
```
## CRN from_file
```python
import crnpy

crn = crnpy.create_crn(from_file= {
    "filename": "ex_crn.txt"
})
```
# View and save as human-readable CRN
To view the *CRN* object in a human-readable format call the *print* function on the object.
```python
print(crn)
```
To save the *CRN* in a human-readable format invoke the *save* method.
```python
crn.save("ex_crn.txt")
```

# Numerical integration
To numerically integrate the *CRN* object invoke the *integrate* method with parameters *t_length* and *t_step*.
```python
t_length = 0.01
t_step = 0.0025
sol_crn = crn.integrate(t_length, t_step)
```
> [!NOTE]
> *integrate* maps the *CRN* to a mass-action ordinary differential equation (ODE) and applies [SciPy's *solve_ivp*](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html). This means that the time-trajectory will start from *crn.initial_concentrations* and time will start from zero increasing in steps of *t_step* until *t_length-t_step*.

# Distance between CRNs
To compute the mean-squared error between a subset of chemical species, which are present in both *CRN* objects, invoke the *distance_from* method on a *CRN* object and pass the other *CRN* object as an arguement.

```python
crn_1 = crnpy.create_crn(from_random={
    "number_of_species": 3,
    "number_of_reactions": 2,
    "reaction_molecularity_ratio": {0: 0, 1: 0, 2: 1},
    "product_molecularity_ratio": {0: 0, 1: 0, 2: 1}
})

crn_2 = crnpy.create_crn(from_random={
    "number_of_species": 3,
    "number_of_reactions": 2,
    "reaction_molecularity_ratio": {0: 0, 1: 0, 2: 1},
    "product_molecularity_ratio": {0: 0, 1: 0, 2: 1}
})

print(crn_1)
print(crn_2)

t_length = 10
t_step = 0.0025
distance = crn_1.distance_from(crn_2, ['S_1'], t_length, t_step )
print(distance)
```

# CRNs steady states
The package provides some tools that can be used with Julia to compute the steady states of a given CRN.

```python
import julia
julia.install()
from julia import Main

vars, ode_system = crn_1.steady_states_eqs()

eval_string = f"""
using HomotopyContinuation

@var {vars}

f = [ode_system]

result = solve(f)

solutions(result; only_nonsingular=false, only_finite=false)
"""

solutions = Main.eval(eval_string)
```


