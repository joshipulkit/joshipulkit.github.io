---
layout: page
title: Accurate and scalable electronic-structure methods
description: many-body theory, machine-learned functionals, and software
importance: 4
svg_id: methods
---

Everything above depends on having a method that gives the right answer for the right reason, and on knowing where it stops doing so. Building such methods is what I was trained to do and where most of my own contribution lies.

I keep coming back to the random phase approximation and its relatives, because they have no fitted parameters and their errors can be traced and corrected, as we did for [weak interactions](/publications/#joshi2024rpa) and for [temporary anions](/publications/#ghosal2024resonances). They are also expensive, and two routes around the cost interest me. One is machine learning: a [neural-network functional](/publications/#joshi2026skala) may offer comparable accuracy at lower cost, though it has to be tested case by case. The other is to pass accuracy down a chain of models, fitting each cheaper one to the level above, which is how our [atomistic model of nanoparticles](/publications/#joshi2026screening) reaches millions of atoms.

None of this is of much use if it stays in my own scripts. I implement what I develop in [TURBOMOLE](https://www.turbomole.org/), which research groups in universities and industry already run. I would count it a success if a chemist or materials scientist with no interest in the theory could use these methods and get an answer they can rely on.
