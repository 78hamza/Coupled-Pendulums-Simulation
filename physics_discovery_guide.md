# Physics discovery Guide - coupled pendulums simulation
## 1. start with one pendulum
- set the couplilng constant k = 0
- initialize only pendulum 1 with an angle
- Set the coupling constant k = 0.
- Initialize only pendulum 1 with an angle (e.g., θ₁ = 0.2 rad, θ₂ = 0).=
- Observe: It should behave like a normal pendulum.
- Physics Insight: This confirms that when no coupling exists, the system reduces to two independent pendulums.

## 2. Add coupling
- set k > 0 (exemple 0.5)
- Give an initial angle ot only one pendulum (θ1 = 0.2, θ2 = 0)
- observe: The first pendulum gradually slows down, hwile the second one start oscillating.
- Physics insight: energy is being transforred between pendulums via the coupling.

## 3. Explore energy exchange
- track kinetic + potential energy of each pendulum and hte total energy.
- experiment with different k value:
    - small k: slow, smooth energy transfer
    - large k: faster transfer and stronger synchorinisation
- Physics insight: we will see that total energy is conserved, but shifts bnakc and forth between pendulums.

## 4. synchronization phenomena
- start with both pendulum at slightly different initial angles.
- with coupling, they will often synchornize over time.
- physics insight : this is teh same phenomenon Huygen observed with clocks oscillators tend ot lock in phase through weak coupling.

## 5. Damping effect:
- add a damping term:
    w = -g/l * θ - c*w + k(θ_other, θ)
- try with small c (exemple 0.05)
- observe: oscillations slowly die out.
- Physics insight : models real fricton and air resistance, teaches about energy loss.

