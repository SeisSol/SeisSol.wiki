Assume we are given a reference point __r__ and a normal __n__ pointing from the "+"-side to the "-"-side of a fault segment. How does one describe the motion of the fault?

## Left-lateral and right-lateral
"In a left-lateral (right-lateral) fault, an observer on one of the walls will see the other wall moving to the left (right)." [J. Pujol, Elastic Wave Propagation and Generation in Seismology]

Assume we stand on the "-"-side and look towards the "+"-side, then if the strike vector __s__ points to left, we have a left-lateral motion (for a positive slip-rate). We formalize "points to the left" with:

![equation](https://latex.codecogs.com/gif.latex?l:=u\times(-n))

where __u__ is the unit vector which points up (e.g. (0,0,1) for _enu_ or (0,0,-1) for _ned_).

In SeisSol, the strike vector is

![equation](https://latex.codecogs.com/gif.latex?s:=(-e_3)\times&space;n)

So, e.g., for _enu_ we always have a left-lateral motion, as __s__ and __l__ are parallel, and for _ned_ we always have a right-lateral motion as __s__ and __l__ are anti-parallel.

## Normal and reverse