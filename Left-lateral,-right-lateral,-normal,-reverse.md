Assume we are given a reference point __r__ and a normal __n__ pointing from the "+"-side to the "-"-side of a fault segment. How does one describe the motion of the fault?

## Left-lateral and right-lateral
"In a left-lateral (right-lateral) fault, an observer on one of the walls will see the other wall moving to the left (right)." [J. Pujol, Elastic Wave Propagation and Generation in Seismology]

Assume we stand on the "-"-side and look towards the "+"-side, then if the strike vector __s__ points to left, we have a left-lateral motion (for a positive slip-rate). We formalize "points to the left" with:

![equation](https://latex.codecogs.com/gif.latex?l:=u\times(-n))

where __u__ is the unit vector which points up (e.g. (0,0,1) for _enu_ or (0,0,-1) for _ned_).

In SeisSol, the strike vector is (not normalised)

![equation](https://latex.codecogs.com/gif.latex?s:=(-e_3)\times&space;n)

So, e.g., for _enu_ we always have a left-lateral motion, as __s__ and __l__ are parallel, and for _ned_ we always have a right-lateral motion as __s__ and __l__ are anti-parallel.

## Normal and reverse
"The foot wall (hanging wall) is defined as the block below (above) the fault plane. (...) the hanging wall moves up with respect to the foot wall and the fault is known as _reverse_. (...) the opposite happens and the fault is said to be _normal_." [J. Pujol, Elastic Wave Propagation and Generation in Seismology]

In SeisSol, the dip vector is (not normalised)

![equation](https://latex.codecogs.com/gif.latex?d:=n\times&space;s=n\times(-e_3\times&space;n)=-e_3+n_zn)

We used Grassmann's Identity for the last step. In particular, we observe that the dip vector __d__ is independent of the reference point, as we obtain the same vector for -__n__ and, as __n__ is normalised and

![equation](https://latex.codecogs.com/gif.latex?d_z:=-e_3+n_z^2),

the dip vector always points in -z direction. That is, the "+"-side moves down for _enu_ and the "+"-side moves up for _ned_ (assuming positive slip rate).

Normal or reverse depends also on the reference point. If the reference point is inside the hanging wall (foot wall) the "+"-side corresponds to the hanging wall (foot wall).

In summary, we obtain the following table

| | + = foot wall | + = hanging wall|
| --- | --- | --- |
| z = up | reverse | normal |
| z = down | normal | reverse |

or logically

![equation](https://latex.codecogs.com/gif.latex?\text{isNormal}:=(&plus;=\text{hanging&space;wall})\leftrightarrow(z=\text{up}))

## Example
We have a 60° dipping normal fault with 90° strike and zero rake with _enu_ convention. (That is, the strike is east.) The normal of the fault plane, which points from the foot wall to the hanging wall, is given by

![equation](https://latex.codecogs.com/gif.latex?N:=\frac{1}{2}\begin{pmatrix}1&space;&&space;0&space;&&space;\sqrt{3}\end{pmatrix})

Hence, we set the reference point to __x__ + a __N__, where a > 0 and __x__ is an arbitrary point on the fault. In this case, the reference point is inside the hanging wall and we obtain a normal fault.