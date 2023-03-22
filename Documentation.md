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

