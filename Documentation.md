# Spectral
Spectral data is stored in the Spectral Class object. 

```
CASTEP_bands.Spectral(seed, zero_fermi=True, convert_to_eV = True, flip_spins=False)
```

## Parameters: 

seed : _str_
> CASTEP seed (i.e. seed.cell) 

zero_fermi : _bool, optional_
> Logical flag for internally setting the Fermi energy to 0

convert_to_eV : _bool, optional_
> Logical flag to set internal units to eV _vs_ Ha

flip_spins : _bool, optional_
> Logical flag to exchange spin-up and spin-down electrons




# Spectral.plot_bs

Function for plotting a band structure

```
 CASTEP_bands.Spectral.plot_bs(ax, mono=False, mono_color='k', spin_polarised=False, spin_up_color='red', spin_down_color='blue', spin_up_color_hi='black', spin_down_color_hi='black', pdos=False, fontsize=20, cmap='tab20c', show_fermi=True, fermi_line_style="--", fermi_line_color='0.5', fermi_linewidth=1, linestyle="-", linewidth=1.2, sym_lines=True, spin_index=None, Elim=None, axes_only=False, pdos_species=False, pdos_popn_select=[None,None], band_ids=None)

```

## Parameters
ax : _matplotlib axes object_
> A matplotlib axes object for plotting the bandstructure on

mono : _bool, optional_
> Set the colour of the bands to a single colour

mono_color : _str, optional_
> Select the matplotlib colour of the the bands

spin_polarised : _bool, optional_
> Differentiate between spin-up and spin-down bands for a collinear spin calculation

spin_up_color : _str, optional_
> Set the colour of the spin-up bands in a spin-polarised plot

spin_down_color : _str, optional_
> Set the colour of the spin-down bands in a spin-polarised plot

spin_up_color_hi : _str, optional_
> Set a highlight colour for spin-up bands selected with pdos_select.

spin_down_color_hi : _str, optional_
> Set a highlight colour for spin-down bands selected with pdos_select.

pdos : _bool, optional_
> Calculate the Mulliken projected band structure, requires .pdos_bin file. Should be True in using pdos_select.

fontsize : _int, optional_
> Fontsize for axis text

camp : _str, optional_
> Set the matplotlib colormap cycler

show_fermi : _bool, optional_
> Display a line showing the location of the Fermi energy

fermi_line_style : _str, optional_
> Style of the line showing the Fermi energy

fermi_line_color : _str, optional_
> Colour of the line showing the Fermi energy

fermi_linewidth : _float, optional_
> Width of the line showing the Fermi energy

linestyle : _str, optional_
> Line style for the bands

linewidth : _str, optional_
> Line width of the bands

sym_lines : _bool, optional_
> Show vertical lines marking the position of the high symmetry points

spin_index : _int or array, optional_
> Specify which spin index should be shown for spin-polarised calculation

Elim : _float array, len=2, optional_
> Upper and lower plotting limits for the energy axis

axes_only : _bool, optional_
> Generate only the axes with the symmetry labels and energy axis, do not plot the band structure. 

pdos_species : _bool, optional_
> Use species projection rather than angular momentum when colouring the band structure by Mulliken

pdos_popn_select : _int array, len=2 , optional_
> Array of species index and angular momentum quantum number to highlight bands with that character

band_ids _int array, optional_
> Specify which bands should be plotted
