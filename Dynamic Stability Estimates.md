# Calculate Dynamic Stability Estimates from Static Stability Derivatives

## Dynamic Stability

The static stability inherent to "_Mw_&nbsp;&lt;&nbsp;0" is that when the angle of attack is increased the airplane has a natural initial tendency to counter this by lowering its nose. The airplane has positive static stability.

An airplane with positive static stability is likely to be flyable, but it might still have some annoying quirks. Such a quirk can be a lack of positive dynamic stability.

If the airplane's reaction to increased angle of attack, is at first to lower its nose, but it then never really settles back to stable flight, then the airplane might not be quite as stable as you hoped. If on the other hand the airplane, in addition to positive static stability will by itself return to stable flight after a perturbation, it is said to have positive dynamic stability.

There are in particular two behaviours that we are interested in; the longitudinal behaviour after a slight disturbance to the angle of attack, and the lateral behaviour in case of a small side-slip.


### The principles of the estimates

The way we calculate the estimates is that we employ three simplifications.

The first simplification is to pick only the four most important variables. Four variables is the sweet spot where the results are easy to visualize and interpret but are also useful. To understand how the simplification work, let us for a moment consider an even cruder simplification. Imagine that we wanted to model the dynamic stability of airspeed, and picked just airspeed and vertical speed as our variables. We could then reason that when the airspeed increases the plane will start to climb. When the plane climbs it looses airspeed. When the airspeed decreases the plane will start to descend. In a descent the plane will gain airspeed again. In short, even with this crude two-variable model we reason that we expect to see some kind of oscillation of airspeed and altitude (or vertical speed if you prefer).

The second simplification is, roughly speaking, to pretend that the plane is always at or nearly at its static stability equilibrium. In a banking turn for instance, that is not really the case. A shallow bank probably is very similar to straight and level flight. In a moderate bank however, either the airplane needs to generate more lift or the airplane will eventually start to descend. Most real-world airplanes, if left on their own without neither pilot nor auto-pilot inputs, will eventually (likely in a matter of minutes) end up in a banking and possibly descending turn. We can probably trust estimation results that tell us if the airplane diverges towards a significant bank and whether the airplane does so fast or at a calmer pace. As to what happens once the airplane is in a significant bank, do not expect the estimates to match up well there, as the second simplification is clearly violated then.

The third simplification is that we only consider strictly linear relationships between the variables and that we can project the future development of those variables by adding up the development over small discrete time steps. The development during a time step is mathematically speaking a matter of multiplying a matrix of sensitivities (the static stability ones) with a vector made up of the four variables. It sounds technical and complicated, but it really is not. Say that the roll-right rate of the airplane is thirty degrees per second, then in a one-tenth-of-a-second time step the bank angle will increase by three degrees.


### The 'Stability Deriv Simulation' page

-- **TODO** --


### TODO Long

-- **TODO** --


### TODO Lat

-- **TODO** --
