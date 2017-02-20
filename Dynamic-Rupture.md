SeisSol is verified for a wide range of dynamic rupture problems (Pelties
et al. 2014): it is possible to use branched faults, dipping fault geometries and
laboratory-derived constitutive laws such as the rate-and-state friction law.

#Sign conventions
The following definitions regarding fault and stress orientation are convention. 
The Matlab script /preprocessing/science/stressrotation3D' is available for a correct rotation of initial stress values on arbitrary orientated faults.

###Definitions

Traction = normal vector n * stress tensor  sxyz
Normal stress = negative in compression
Cohesion = negative, must be manually added to stress drop output
(acts on shear stress components, encapsulates the effect of pore pressurization)
Reference point = defines dip direction, starting point of the normal vector n pointing towards the fault, at +y

Fault geometry

Right-handed coordinate system required
            Please, make sure to follow this convention during model/mesh generation!

	z            y					free-surface     North
            ↑        ↗					            ↑        ↗
↑   ↗							↑   ↗
↑ →→→ x			=  			↑ →→→ 	East
           -z						       depth

Arbitrary fault orientation possible, except a fault in the xy-plane, i.e. parallel to the free surface

Output in fault coordinate system
	n = normal vector, from + y → - y
	s = along-strike vector
	d = along-dip vector, pointing in -z direction (downwards)

         nx		           ny					                -sy*nz
n = ( ny )		s = ( - nx ) * sqrt ( nx^2 + ny^2 )		d = (    	     sx*nz       ) / || d ||
         nz		           0					          sy*nx - ny*sx	

#Friction laws
### Linear-Slip Weakening Friction
### Rate-and-State Friction