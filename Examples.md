Here are some examples of the sort of plots that can be produced using CASTEP-bands. All of the files needed to reproduce these examples can be found in the Examples folder.

# Si 
What set of examples would be complete without Si...

## Simple band structure

Starting off with Si2, we have short code to produce a band structure

```python
import numpy as np
from CASTEPbands import Spectral
import matplotlib.pyplot as plt
import matplotlib

# Set up Matplotlib for publication quality figures
matplotlib.rc('text', usetex = True)
plt.style.use("classic")
matplotlib.rcParams['mathtext.fontset'] = 'stix'
matplotlib.rcParams['font.family'] = 'STIXGeneral'

# Fig, ax and properties
fig,ax=plt.subplots()
fontsize=20

# Initialise the bands data
Si_bands  = Spectral.Spectral('Si',zero_fermi=True)

# Plot simple band structure
Si_bands.plot_bs(ax)
```


[[https://github.com/zachary-hawk/CASTEP_bands/blob/main/Examples/Si_bands/Si_bands.png]]


## Si density of states

Some more code resulting in a density of states.

```python
import numpy as np
from CASTEPbands import Spectral
import matplotlib.pyplot as plt
import matplotlib

# Set up Matplotlib for publication quality figures
matplotlib.rc('text', usetex = True)
plt.style.use("classic")
matplotlib.rcParams['mathtext.fontset'] = 'stix'
matplotlib.rcParams['font.family'] = 'STIXGeneral'

# Fig, ax and properties
fig,ax=plt.subplots()
fontsize=20

# Initialise the bands data
Si_bands  = Spectral.Spectral('Si',zero_fermi=True)

# Plot simple band structure
Si_bands.plot_dos(ax)

```

[[https://github.com/zachary-hawk/CASTEP_bands/blob/main/Examples/Si_dos/Si_dos.png]]


## Bandstructure and DOS with grid spec

Here is an example of a more involved plot using ```gridspec``` to display a bandstructure and dos side-by-side

```python
import numpy as np
from CASTEPbands import Spectral
import matplotlib.pyplot as plt
import matplotlib
import matplotlib.gridspec as gridspec

# Set up Matplotlib for publication quality figures
matplotlib.rc('text', usetex = True)
plt.style.use("classic")
matplotlib.rcParams['mathtext.fontset'] = 'stix'
matplotlib.rcParams['font.family'] = 'STIXGeneral'

# A more complicated version with bands and dos side by side using gridspec

fig = plt.figure(figsize=(10,8))
gs = gridspec.GridSpec(1, 2,wspace=0.15, width_ratios = [3,1.5])

bs_ax = fig.add_subplot(gs[0])
dos_ax = fig.add_subplot(gs[1])


fontsize=20

# Initialise the bands data
Fe_bands  = Spectral.Spectral('Fe_bands',zero_fermi=True)
# Initialise the dos dat
Fe_dos  = Spectral.Spectral('Fe_dos',zero_fermi=True)

# Band structure axis, add some customisations

Fe_bands.plot_bs(bs_ax,
                 mono=True,
                 mono_color='blue')

# Dos axis, turned on its side
Fe_dos.plot_dos(dos_ax,
                swap_axes=True,
                color='blue',
                labely = False)

```

[[https://github.com/zachary-hawk/CASTEP_bands/blob/main/Examples/Si_bands_dos/Si_bands_dos.png]]

# Mulliken projections in Fe

Here we show some examples of how using the ```pdos``` flag in both band structures and dos can show information about the orbital populations

## Fe bandstructure 
Using the ```pdos``` flag applies the orbital character at each k-point. The blending of the colours shows the proportion of each orbital at each point. 

```python
import numpy as np
from CASTEPbands import Spectral
import matplotlib.pyplot as plt
import matplotlib

# Set up Matplotlib for publication quality figures
matplotlib.rc('text', usetex = True)
plt.style.use("classic")
matplotlib.rcParams['mathtext.fontset'] = 'stix'
matplotlib.rcParams['font.family'] = 'STIXGeneral'

# Fig, ax and properties
fig,ax=plt.subplots()
fontsize=20

# Initialise the bands data
Fe_bands  = Spectral.Spectral('Fe',zero_fermi=True)

# Plot simple band structure
Fe_bands.plot_bs(ax,
                 pdos=True,
                 Elim=[-7,20])
``` 

[[https://github.com/zachary-hawk/CASTEP_bands/blob/main/Examples/Fe_bands/Fe_bands.png]]


## Fe PDOS

We can split the DOS up into different contributions using the ```pdos``` flag.

```python
import numpy as np
from CASTEPbands import Spectral
import matplotlib.pyplot as plt
import matplotlib

# Set up Matplotlib for publication quality figures
matplotlib.rc('text', usetex = True)
plt.style.use("classic")
matplotlib.rcParams['mathtext.fontset'] = 'stix'
matplotlib.rcParams['font.family'] = 'STIXGeneral'

# Fig, ax and properties
fig,ax=plt.subplots()
fontsize=20

# Initialise the bands data
Fe_bands  = Spectral.Spectral('Fe',zero_fermi=True)

# Plot simple dos with projected mulliken
Fe_bands.plot_dos(ax,
                  pdos=True,
                  Elim=[-7,20],
                  dE=1e-1,
                  pdos_colors = ['blue','red','green','black']) # We have 4 angular momenta, s,p,d,f so specify 4 colours
```
[[https://github.com/zachary-hawk/CASTEP_bands/blob/main/Examples/Fe_dos/Fe_dos.png]]


### Notes
These types of plots let us extract interesting information about the electrons in the material. For example, we can see that the electrons at the Fermi energy are of _d_ character and that these bands are localised, as one should expect for a ferromagnet. 