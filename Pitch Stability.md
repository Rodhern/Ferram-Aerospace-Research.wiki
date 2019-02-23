# Exported pitch stability

## Dove example (continued)

When we want to examine the expected performance of our new plane design in the SPH we more often than not turn to the FAR stability derivatives page.

On a [previous wiki page](https://github.com/Rodhern/Ferram-Aerospace-Research/wiki/Octave-Example) I compared the stock Dove aircraft to two modified versions that I built. I chose arbitrary cruise flight conditions for my comparisons. The comparisons were made for (speed and altitude) mach 0.70 at 12km, and mach 1.25 at 12km (flaps and gear up every time). The comparisons showed that the stock Dove was a far sleeker aircraft than my two modified variations (Dove-L1 and Dove-L2). The result did not exactly come as a surprise, yet we suspect that there might be more to the story than that.

By default FAR finds the angle of attack (AoA) that is sufficient to maintain level (unaccelerated) flight. That certainly makes sense. What is not immediately shown on the stability derivatives page, is how hard the kerbal pilot must pull back on the yoke to maintain said level flight attitude. The information is by no means secret &mdash; it is graphed in yellow on the "Static Analysis" page. Still, cruise performance is going to suffer when you keep in that yoke back pressure, even if it is the trim carrying the load. The assumption here is that a stable flight attitude is maintained by appropriate deflection of the control surfaces; viz. reaction wheels and engine thrust vectoring are turned off or ignored. The deflected control surfaces increase the drag of the otherwise sleek aircraft design. Also, it is common that deflected control surfaces decrease lift and that the aircraft in turn requires an even steeper angle of attack with further increased drag as a result.


*... to be continued ...*
<!--
### The effect of Cm

note: Interim version
Cm export is added in this commit:
https://github.com/Rodhern/Ferram-Aerospace-Research/commit/00ca8126c3200745e2e1b5fd9f7d873fae33de30

-->
