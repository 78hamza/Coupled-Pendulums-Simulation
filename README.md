# Coupleed pendulum simulation in C
## Project overview:
The main goal of this project is to explore an dunderstand physics concepts deeplyu by simulatinig them unsing C programming.
By building the coupled pendulum simulation, we aim to:
- observe oscillatory motion and energy transfer in real time.
- study how coupling effects dynamics between interacting systems
- learn how mathematical physics equations translate into code.
- Develop intuition about motion, forces, and conservation laws.
This project is as much about physics discovery as it about coding.

## Physics background
A coupled pendulum system of two pendulums connected by a spring or rod,
where each pendulum influences the other.
- θ1, θ2: angles of pendulum 1 and 2.
- m: masse of each pendulum
- l: length of pendulums
- g: gravitaional acceleration
- k: coupling constant
equation of motion (small-anlge approximation)
    w1 = -g/l * θ1 + k(θ2 - θ1)  w = d(d(θ))
    w2 = -g/l * θ2 + k(θ1 - θ2)

Here, the coupling term represents the interaction between the pendulums and allows use to exploter eneregy transfer and synchrozatin phenomena.

## Learning Approach
- use Euler's method to simulate motion step by step
- record θ1, θ2, w1, w2, over time to analyze behavio
- visualize result to see energy exchange and oscillatory patterns
- modify parmaters (length, coupling, initial angles) to experiment observe effects
Throught these steps, the project encourages hands-on learning of physics rather than just coding.

### Simulation learning outcomes
By running and expermenting with this simulation, we will:
- develop a deeper intuition of pendulum dynamics and coupled systems.
- understand how foces and energy intercact in oscillatory systems;.
- Gain experience in translating mathematical models in computational simulations.
- Learn how to observe and analyze physics phenomena via code.

