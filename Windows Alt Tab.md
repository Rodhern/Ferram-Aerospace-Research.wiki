# Export without leaving the SPH (Windows)

## The four ways to export FAR analysis data

In [Rodhern's update 4](https://github.com/Rodhern/Ferram-Aerospace-Research/releases/tag/v0.15.9.1_Rodhern_update_4) there are now four ways to export FAR analysis data from the editor (SPH) to a file (deep in the GameData folder). What may not be immediately obvious is that all four ways work well with Windows task switching (Alt-Tab).

As usual I will make all examples Octave examples. Also in each example I will assume that we use ".../GameData/FerramAerospaceResearch/Plugins/PluginData/" as our working directory.

![Octave, set working directory](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img00a-OctaveDir.jpg)


### On the fly export (Stability Derivatives)

The first (and oldest) of the four ways to export FAR analysis data is the button labelled "Export Stability Derivatives" on the 'Stability Derivatives' page. This will *append* a set of stability derivatives to the file named "sdexport.txt". The file is in Octave format, but it is a text file that can be read by humans as well.

This export method is best used to compare the effects of different model modifications while designing in the SPH. It is not much different from using the "Calculate Stability Derivatives" button, but it saves you having to write the results on a paper note. It is a good idea to use the craft name to tell the design modifications apart; that way you can load the modifications later in the SPH (if you remember to save them), and you can easily identify the designs in the exported data (the craft name is saved along with the other exported data).

![Octave, load sdexport](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img01a-LoadSDExport.jpg)


### A word of caution

The new iteration algorithm in [Rodhern's update 4](https://github.com/Rodhern/Ferram-Aerospace-Research/releases/tag/v0.15.9.1_Rodhern_update_4), that is used when calculating stability derivatives, takes angle of attack and pitch control surface deflection into account. The new iteration algorithm has a weakness where it gets quite confused if the root part is not a traditionally oriented (nose forward, ceiling up) cockpit. In untraditional craft configurations the algorithm may indirectly feed in improper control surface deflection, and more often than not that will in turn prevent you from getting and exporting usable data.

Remember that you can reroot your craft, add probe cores, rotate away and do all kinds of other trickery in the SPH &mdash; you don't have to save your design when analysing and exporting FAR analysis data &mdash; then simply reload the craft when you are done playing around.


### Looped calculations (Stability Derivatives)

The second way is much like the first way, but used when one speed and altitude is not enough to evaluate the performance differences between two or more candidate designs.

Let me illustrate by way of an example. Say I want to compare wing incidence angle to optimise sea level cruise performance. An example configuration script might look like this; note that if you are happy with the default configuration, or the configuration change you did last, there is no reason to reconfigure.

![Octave, save sdexpcfg](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img02a-ConfigureSDExpCfg.jpg)

Notice that you can reconfigure the loop parameters without leaving the SPH; you task switch away, but you leave the editor running. The new list of speeds and altitudes is effective immediately. Now all I have to do is run an export sweep for each aircraft configuration that I am interested in.

![SPH, export loop, stability derivatives](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img02b-RunLoopedCalculations.jpg)

I ran an export sweep with wing incidence at zero and tweaked to one, two, three and four degrees respectively.


### Comparing results

In this section I will look at the results I exported in the previous section. I will not be doing anything KSP related per se, so you may want to skip ahead to the next section.

If I want to find the best performance I have to decide what "best" means. At [this wiki page](https://github.com/Rodhern/Ferram-Aerospace-Research/wiki/Pitch-Stability) we looked at cruise fuel efficiency measured by the Newton seconds required to propel the aircraft one meter. The engine ISP (specific impulse) determines the Newton seconds we get from a unit of fuel; for our purpose we only care about the Newton seconds though.

We could consider different (but related) definitions for "best". Say we want to loiter, in that case we want to use the least engine force. The configuration that gives the least drag will use up our available 'fuel Newton seconds' the slowest.

Perhaps a bit contrived, but just for fun, if the power supplied is not from a jet engine, say we are out of fuel (gliding), or say we are using old style airplane engine and propeller, how do we maximize the time aloft? The point is that in this case it is not just a question of low drag but also slow speed.

We have a strong expectation that the three mentioned speeds will be in particular order: The slowest is the maximum glide endurance (let us ignore the fact that our results are calculated for level flight and just call it close enough), next is the minimum drag (which is almost the same as optimal lift-to-drag ratio), and the fastest of the three is the best fuel economy (best range). For each of the three definitions of "best" we can run through all our exported data, i.e. for all speeds (and altitudes if our example had been more complex) from all export loop executions (in our case different wing incidence), and that way identify the 'best' scenario.

In this script I find the drag force (in Newton) and the corresponding power requirement (in kW) and fuel consumption (in Ns/m). Then I list the best scenario for each.

![Octave, cruise performance](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img02c-CompareCruisePerformance.jpg)

The best scenario for minimum power requirement is the 3 degree incidence variant at mach 0.26. It requires 500 kW (670 hp), but supposedly it is the best this thirteen tonne aircraft can do.

The minimum drag scenario is the 2 degree incidence variant at mach 0.28. It produces 5.4 kN of drag; easily overpowered by any of the jet engines in KSP.

The best sea level cruise fuel efficiency is the 3 degree incidence variant at mach 0.31. It consumes about 55 Ns/m, which by the way is not too different from the (high altitude) cruise performance of the Dove variants [discussed earlier](https://github.com/Rodhern/Ferram-Aerospace-Research/wiki/Pitch-Stability).

My conclusion is that the best incidence is 2 degrees. I think it is probably a bit random that the 3 degree version 'wins' two of three "best" measurements. The following plot shows the similarity between the 2 degree and 3 degree variants.

![Drag graph (script)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img02d-PlotDragScript.jpg)

![Drag graph (figure)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img02e-DragGraph.jpg)

I did briefly play with a two and a half degree variant, but it seemed quite similar to the 2 degree and 3 degree variants, and was not universally better than any of them.


### A caveat with jet engines

Just looking at the zero incidence airplane, the in-editor performance figures are way better than the 'actual figures' from "flight testing". I was quite surprised by this. I was even more surprised to find that in KSP 1.3.1 with FAR the air intake and jet engine have a very significant impact on the total drag.

As far as I can tell an open air intake produces quite a bit of drag and so does an idling engine. The editor probably assumes the most optimistic scenario, which would be engines running at full power and air intakes closed.

A lot of these issues can be softened with a bit of in-editor trickery. For the purpose of calculating aerodynamic performance a circular air intake (50kg 1.25m) can be replaced by a disc battery (also 50kg 1.25m). Just don't save your mutilated aircraft design, unless you mark it so as to not confuse it with the proper aircraft design model later on.


### Graph export (Static Analysis)

You probably do not notice the third export option unless you look for it. When you do a static analysis AoA or Mach sweep, the most recent graph data is saved to "AoASweepData.m" or "MachSweepData.m" respectively. Only the latest data is kept (the files are overwritten).

The exported values are in human readable M-file format. Once auto-exported you can easily access the graph data. Say you simply want to plot the L/D curve yourself.

![Plot LD (script)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img03a-PlotLDScript.jpg)

![Plot LD (figure)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img03b-LDGraph.jpg)


### Table export (Static Analysis)

The final (and newest) of the four ways to export FAR analysis data is the button labelled "Run Export Sweep" on the 'Static Analysis' page. This button lets you calculate Cl, Cd and Cm for a range of AoAs and Mach numbers. The results are stored as semicolon separated values in the file "StaticAnalysisSweepDataExport.txt". The file is overwritten every time the button is used.

This export method is useful if you want to use a spreadsheet or other such tool later on.

![SPH, export loop, static analysis (button)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img04a-RunTableExport.jpg)

![SPH, export loop, static analysis (ok)](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img04b-TableExportOk.jpg)

It was easy enough to import the values to my installed version of Open Office &mdash; once I Googled that you have to pick "Text CSV" in the open dialog.

![Import as CSV](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img04c-ImportAsCSV.jpg)

![Spreadsheet](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img04d-ImportedCSV.jpg)

The range of AoAs and Mach numbers used are defined as two lists in the file "saexpcfg.txt". The configuration file is fairly straight forward to edit 'by hand'. An other option is to use a configuration script much like the one above used for "sdexpcfg.txt".

![Octave, save saexpcfg](http://www.act-consult.net/Rodhern/Games/KSP/Temp3/WinAltTab-Img04e-ConfigureSAExpCfg.jpg)
