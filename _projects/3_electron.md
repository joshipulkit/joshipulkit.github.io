---
layout: page
title: Electron-driven chemistry and weak interactions
description: temporary anions, radicals, and the forces between molecules
importance: 3
svg_id: nir
---

An electron that collides with a molecule is sometimes captured for a very short time before it leaves again. In that time it can weaken a bond enough to break it, or hand its charge to something else. This is one of the ways ionising radiation damages DNA, and the same process occurs in the upper atmosphere, in interstellar clouds and in the plasmas used to etch microchips. I spent most of my PhD on these short-lived negative ions. They are awkward for theory because the usual methods assume that every electron stays bound, and here one of them does not.

Radicals raise a different problem with a similar cause. A molecule with an unpaired electron attracts its neighbours through weak forces that standard density functionals describe poorly, and those forces decide where a radical goes and what it reacts with.

In both cases I want methods that work without being tuned for each new molecule. For temporary anions, [we found](/publications/#ghosal2024resonances) that density functional theory gives good energies and lifetimes once the potential acting on the extra electron accounts for the way the other electrons polarise around it. For weak interactions, [we showed](/publications/#joshi2024rpa) that adding a correction for single excitations to the random phase approximation removes much of its error for open-shell molecules, which had been its weak spot.

So far all of this is for isolated molecules. Most of the chemistry I care about happens in water or on a surface, where the neighbours change how long an electron stays and what happens while it is there. That is where I want to take these methods next, with radiation damage and atmospheric chemistry as the problems I have in mind.
