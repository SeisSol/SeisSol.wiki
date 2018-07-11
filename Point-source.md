# Using a an NRF file in SeisSol
Add the following section to your parameter file:
```
&SourceType
Type = 50
FileName = 'source.dat'
/
```
Where source.dat as the following format
```
header line (e.g. 'Seismic Moment Tensor')
M11 M12 M13
M21 M22 M23
M31 M32 M33
header line (e.g. 'Number of subfaults')
nsubfaults
header line (e.g. 'x y z strike dip rake area Onset time')
x y z strike dip rake area Onset time
header line (e.g. 'source time function)
dt ndt
header line (e.g. 'samples')
STF(0)
STF(0)
STF(0)
 0.0
 7.02227144367e-06
 1.40445428873e-05
 2.1066814331e-05
 2.80890857747e-05
 3.51113572184e-05
 4.2133628662e-05
