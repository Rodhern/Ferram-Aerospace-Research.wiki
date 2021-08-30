# Static Stability Derivatives (part 1a)

## Reaction to an updraft (downward velocity)

To better understand what a static stability derivative may show, let us focus on a particular entry. Let us look at first column (_Zw_, _Xw_ and _Mw_). The column describes what happens when '_w_' (downward velocity) is increased from zero (level flight) to a small positive value (descent). Let us in particular look at _Mw_, the tendency for the airplane to pitch up (or down) as '_w_' is increases. _Mw_ is a good example because it is an important factor in aerodynamic stability, and at the same time it is one of the easier derivatives to get an intuitive mathematical understanding of. In normal cruise '_w_' and _Mw_ are both zero, i.e. level flight and steady pitch attitude. That means that an increased '_w_' is the same thing as a positive '_w_', an increased _Mw_ is the same as a positive _Mw_ and decreased _Mw_ is the same as negative _Mw_.

Imagine our airplane cruising happily along in still air and then enter an area with rising air. Presumably the balance of the stable cruise flight (in the still air) is disturbed by the sudden change to the relative velocity of the airplane (relative to the surrounding air mass). As the airplane enters the rising air, from the airplane's perspective, it feels like the airplane is no longer in level flight, but now in a descent.

Several possible aerodynamic behaviours might be reasonably expected as the airplane enters rising air. I think most of us will agree that it is reasonable to expect the updraft to somehow push the airplane upwards. Indeed, that particular expectation is so reasonable that it is included in the FAR stability derivatives tool tip for _Zw_; the negative _Zw_ value means that, all else being equal, the vertical velocity will tend back towards zero. It is less obvious what happens to the forward speed of the airplane when the airplane enters rising air, and in fact it is possible to design airplanes with positive or negative _Xw_. Finally, what we really wanted to know is, when the airplane enters rising air, will its nose pitch up or down?


### _Mw_ stability

We characterise a stability derivative as positive static stability if the initial resulting trend of the disturbance is in the direction we consider beneficial. If the trend is in the opposite direction it is characterised as negative static stability. If there is little or no trend we call it neutral static stability. Positive static stability is highlighted with a green font, and negative static stability is highlighted with a red font. The FAR analysis will not identify neutral static stability, and will instead simply use a green or red font based on the sign of the derivative, regardless of how close to zero the number is.

-- **TODO** --


### _Zw_ vertical sensitivity

Now that we understand _Mw_, let us look at _Zw_ and _Xw_ too.

-- **TODO** --


### _Xw_ (theoretical value)

The final 'updraft derivative' to look at is _Xw_.

-- **TODO** --


### Discrepancy in _Xw_

-- **TODO** --


#### Original _Xw_ formula
-- **TODO** --

#### _Xw_ formula remark
-- **TODO** --

#### Altered _Xw_ formula
-- **TODO** --


### Deploy the brake fins

We do not have any particular reason to aim for a negative _Xw_, but if we want to see if we can create such a design just for the fun of it, then we should design it so that the increased drag portion exceeds the forward lift portion of the _Xw_-effect. The first thing that comes to mind, is that we need more drag to do that. Technically we want a great amount of 'increased drag' as a function of angle of attack, but in practical terms, in order to produce a big drag increase, we need a lot of drag to start with. One way to solve that problem is to install brake fins, like the curious but potent brake fins on this modified airplane.

![Attached brake fins (flush)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/2020-03-Stab21-Img03a-BrakesFinsFlush.jpg)

When fully active, the brake fins will create a great amount of drag. The fully extended brake fins will at least quadruple the drag of the airplane, and in some landing-like configurations it is more like a ten fold increase in drag.

![Attached brake fins active](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/2020-03-Stab21-Img03b-BrakesFinsActive.jpg)

With the brake fins in their travel setting the stability derivative _Xw_ for the modified airplane shows 0.083 (1 km, mach 0.3). With fully deployed brake fins _Xw_ shows -0.123. The airplane *is* easier to land with brake fins deployed, but I doubt that it is the _Xw_ sign change that makes the difference. Still, the point is that we *can* modify our airplane design to manipulate _Xw_ if we want.
