# Background

This data visualization represents the quantum mechanical model for a particle in a one-dimensional box. 

The behavior of this system is governed by the schrodinger equation. It has several interesting characteristics:

* Energy is quantized, which means the energy of the particle can only have certain discrete values, and the energy can never be zero.

* We cannot predict exactly where the particle will be at any time, or what its momentum will be. Instead, the particle is represent by a wave function.

* The wave function, when squared, gives us a probability distribution for the location of the particle. This represents the likelihood that the particle will be found at a given location.

# Functionality & MVP

* The main feature will be a dynamic graph that displays the wave function for the particle with location on the x axis and the magnitude of the wave function on the y-axis. 

* The graph will oscillate in time, and it will change dynamically as the user can adjust various variables in the system. 

* These variables will include the length of the box, the energe level of the system, and the rate of the oscillation.

* Also, this project will include a link to a description of the quantum particle in a box.

# Wireframes

* Single screen

* Nav with title, links to my github, linkedin, and a link to the wikipedia page on the particle in the box

* Main element in center is a large graph where the wave function is displayed and oscillates.

* To right of main is a set of sliders that allow users to adjust variables in the equation, resulting in a different looking wave equation

# Architecture and Technologies

* Javascript for the logic of the mathematical equations and sliders

* HTML5 Canvas to draw the wave functions

* Webpack to bundle js files

# Implementation Timeline

**D1:** 
* Finish Proposal
* Review past canvas projects and tutorials
* Play around with canvas

**D2:**
* Render a static wavefunction using canvas

**D3:**
* Allow the wavefunction to change over time

**D4:**
* Implement sliders, and have wavefunction change when sliders are adjusted.

**D5:**
* Style the project
* Add extraneous links, title, nav links, etc

**D6-7:**
* Host on web

# Bonus features

* Display the equation that is being rendered, with variables that update as sliders are adjusted.
* Make gradients rather than just line graphs
* Render probability distribution in addition to wave equation
* Allow for superposition of one or more energy levels.
* Add another graph for momentum
* Add more complex systems beyond particle in a box