# Exported pitch stability

## Dove example (continued)

When we want to examine the expected performance of our new plane design in the SPH we more often than not turn to the FAR stability derivatives page.

On a [previous wiki page](https://github.com/Rodhern/Ferram-Aerospace-Research/wiki/Octave-Example) I compared the stock Dove aircraft to two modified versions that I built. I chose arbitrary cruise flight conditions for my comparisons. The comparisons were made for (speed and altitude) mach 0.70 at 12km, and mach 1.25 at 12km (flaps and gear up every time). The comparisons showed that the stock Dove was a far sleeker aircraft than my two modified variations (Dove-L1 and Dove-L2). The result did not exactly come as a surprise, yet we suspect that there might be more to the story than that.

By default FAR finds the angle of attack (AoA) that is sufficient to maintain level (unaccelerated) flight. That certainly makes sense. What is not immediately shown on the stability derivatives page, is how hard the kerbal pilot must pull back on the yoke to maintain said level flight attitude. The information is by no means secret &mdash; it is graphed in yellow on the "Static Analysis" page. Still, cruise performance is going to suffer when you keep in that yoke back pressure, even if it is the trim carrying the load. The assumption here is that a stable flight attitude is maintained by appropriate deflection of the control surfaces; viz. reaction wheels and engine thrust vectoring are turned off or ignored. The deflected control surfaces increase the drag of the otherwise sleek aircraft design. Also, it is common that deflected control surfaces decrease lift and that the aircraft in turn requires an even steeper angle of attack with further increased drag as a result.


### The effect of Cm

The aircrafts need deflected control surfaces to maintain their appropriate angle of attack in cruise flight, and they all pay a performance penalty for that. There might however, be considerable variation in the size of the penalty. For instance the aircrafts do not need to deflect control surfaces equally far.

Let us assess the nose dropping tendency of the above mentioned Dove variations. We could simply look at the static analysis, but it might be easier to export Cm (the pitch moment) along with Cl and Cd. The approximate effectiveness of the pitch control surfaces is indirectly known, either by playing around with the static analysis or as a somewhat camouflaged Me value. Export of Cm was added in [this commit](https://github.com/Rodhern/Ferram-Aerospace-Research/commit/00ca8126c3200745e2e1b5fd9f7d873fae33de30), but is not really all that helpful.

Formally the stock Dove is the most agile (best Me), but it is also the one with the strongest nose down moment (most negative Cm). An appreciable portion of the Dove's nose heaviness is due to the fuel filled nose cone adapter. Of course the Dove will not be cruising about with its tanks full for much of the time, so maybe it is more relevant to evaluate the cruise performance at a partially fuelled state &mdash; say with the nose cone adapter empty and all other tanks full.


### Model modifications compared

Let us make some observations about the Dove variations based on the (elevators neutral) stability derivatives results. All three variations need about 10 degrees angle of attack at mach 0.70 at 12km. I think it is fair to say that the Dove simply does not like to cruise 'slow', and at 10 degrees AoA the Dove considers mach 0.70 to be slow speed at 12km. It may not be entirely relevant to scrutinise cruise performance at this speed and altitude, as the Dove simply is not designed for that role. At mach 1.25 the story gets more interesting. At this speed the required angle of attack is in the neighbourhood of 3 degrees.

In its partially fuelled state, even at mach 1.25 at 12km the stock Dove is in somewhat 'slow' cruise and needs robust yoke back pressure. Although the result is difficult to measure with precision, I think it is fair to say that the partially fuelled stock Dove slow cruise angle of attack in this situation is closer to 5 degrees than it is to 3 degrees. One morale of the story is that the original cruise flight fuel efficiency estimates (from the [mentioned wiki page](https://github.com/Rodhern/Ferram-Aerospace-Research/wiki/Octave-Example)) probably overrated the performance, particularly of the stock Dove variation. In the end the stock Dove fuel consumption in a mach 1.25 12km cruise probably is in the 50 to 55 Ns/m range &mdash; quite a bit more than the original estimate of less than 40 Ns/m.

Now, how about the performance penalty for the Dove-L1 and Dove-L2 variations? If I shuffle the fuel around &mdash; say take out 40 units of fuel from each of the two rear fuel pods to get comparable configurations, then the Dove-L1 fuel consumption estimate for mach 1.25 12km cruise ends up around 55 Ns/m and the Dove-L2 fuel consumption estimate around 60 Ns/m. My modified variations (Dove-L1 and Dove-L2) are not efficient supersonic aircrafts. On the other hand both modified variations fare better at high subsonic cruise speed; possibly able to achieve fuel consumption as good as 45 Ns/m at mach 0.85 at 12km.


*... to be continued ...*
<!--
### Summary

TODO conclusion about the performance data; broadly speaking correct as is/was in that: "my modifications are poor"; but data did exaggerate e.g. stock Dove mach 0.85 12 km cruise performance;


## Windows tabbing from the SPH

TODO comment about export and Windows process tab from editor to Octave;

-->
