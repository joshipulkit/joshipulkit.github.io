---
layout: page
title: Molecules and materials under light
description: spectroscopy, excited states, and electron dynamics in real time
importance: 1
svg_id: light
---

Most of what we know about molecules comes from shining light on them. An absorption spectrum is a fingerprint, and it is how a compound is recognised whether it sits in a cuvette or in an interstellar cloud. Devices that turn light into electricity, or electricity into light, depend on what the electrons do in the first moments after a photon arrives.

I simulate this directly, by following the electrons in time while a light pulse passes. The appeal is that the same calculation handles a weak lamp and an intense laser pulse, and nothing has to be assumed in advance about which excitations matter. The weakness is the usual one in density functional theory: the answer depends on an approximate functional, and for excited states it is often unclear how far to believe it. In [recent work](/publications/#joshi2026skala) we tried a functional that a neural network had learned from ground-state data alone. It had never been shown an excited state, yet for ordinary valence excitations it did about as well as the functionals people normally reach for. It did worse for charge-transfer and Rydberg states, so we now know where learned functionals need more work.

What I would like, eventually, is for a group planning a spectroscopy or strong-field experiment to be able to run the calculation first and trust it enough to change what they measure. Jena is a good place to attempt this, with the nonlinear optics research of the [CRC/SFB 1375 NOA](https://www.noa.uni-jena.de/) close by.
