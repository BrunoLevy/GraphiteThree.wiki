# Optimal Transport will transport you far far away long long time ago !

_A journey into semi-discrete optimal transport land_

In this tutorial, you will learn:
- what is optimal transport from a *physics*, *mathematics* and *computer science* perspective
- what is *semi-discrete* optimal transport
- how to program your own semi-discrete optimal transport at home

# Intuition

[[arma_sphere.gif]]

Optimal Transport is a mathematical theory that studies ways of
deforming shape A (here an "armadillo") into shape B (here a sphere)
while minimizing some definition of "effort".

It has some close connections with the "principle of least action" in
physics. This principle says that "electricity takes the shortest
path", and also much more general things. It resembles "minimizing the
effort" in Optimal Transport.

In some cases, Optimal Transport and the principle of least action are
*equivalent* !  In the beginning of the 2000's, astrophysicists and
mathematicians used it to "turn back time in the Universe" (see
[this article published in Nature](https://arxiv.org/abs/astro-ph/0109483)).

[[z0.png]]

At that time, their methods worked like that: Suppose you
have a map of the Universe, with the positions of all the
galaxies. What you want to do is "going back in time", and find the
trajectories of all the galaxies, from the origin to now.

[[zinfty.png]]

It is supposed that at earlier times, the Universe was
much densier, hotter and homogeneous. So we are going to suppose (for
now) that all galaxies were intially arranged regularly, for instance
on a regular grid, like in the image above.

[[coupling.png]]

Now the question is knowing which galaxy went where,
or which "point on the grid" (blue points) corresponds to which "data
point" (red point), how can we do that ?

So we want to know which blue point goes with which red point. What is
a *physical* way of knowing that ? By minimizing a physical quantity,
the integrated kinetic energy, also called the action.

And through a
[nice theorem due to Jean-David Benamoun and Yann Brenier](https://link.springer.com/article/10.1007/s002110050002),
minimizing the action is equivalent to minimizing the sum of
the squared lengths of all black segments.

One possible way of doing that is testing all configurations. There
are `n!` of them, not feasible in practice. Fortunately, there is an
algorithm that works in `n^2log(n)` [Bertsekas's
auctions](https://web.mit.edu/dimitrib/www/Auction_Encycl.pdf). It is
what was used in the 2000's

_WIP_


# References and links

- [Twitter thread](https://twitter.com/BrunoLevy01/status/1534074335962574848)
- [Physics Magazine](https://physics.aps.org/articles/v15/75)
- [Physical Review Letters](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.128.201302)
