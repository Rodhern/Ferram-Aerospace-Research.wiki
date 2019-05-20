# Export without leaving the SPH (Windows)

## The four ways to export FAR analysis data

In [Rodhern's update 4](https://github.com/Rodhern/Ferram-Aerospace-Research/releases/tag/v0.15.9.1_Rodhern_update_4) there are now four ways to export FAR analysis data from the editor (SPH) to a file (deep in the GameData folder). What may not be immediately obvious is that all four ways work well with Windows task switching (Alt-Tab).

As usual I will make all examples Octave examples. Also in each example I will assume that we use ".../GameData/FerramAerospaceResearch/Plugins/PluginData/" as our working directory.

*... <!-- todo --> insert image ...*


### On the fly export (Stability Derivatives)

The first (and oldest) of the four ways to export FAR analysis data is the button labelled "Export Stability Derivatives" on the 'Stability Derivatives' page. This will *append* a set of stability derivatives to the file named "sdexport.txt". The file is in Octave format, but it is a text file that can be read by humans as well.

This export method is best used to compare the effects of different model modifications while designing in the SPH. It is not much different from using the "Calculate Stability Derivatives" button, but it saves you having to write the results on a paper note. It is a good idea to use the craft name to tell the design modifications apart; that way you can load the modifications later in the SPH (if you remember to save them), and you can easily identify the designs in the exported data (the craft name is saved along with the other exported data).

*... <!-- todo --> insert example ...*


### A word of caution

The new iteration algorithm in [Rodhern's update 4](https://github.com/Rodhern/Ferram-Aerospace-Research/releases/tag/v0.15.9.1_Rodhern_update_4), that is used when calculating stability derivatives, takes angle of attack and pitch control surface deflection into account. The new iteration algorithm has a weakness where it gets quite confused if the root part is not a traditionally oriented (nose forward, ceiling up) cockpit. In untraditional craft configurations the algorithm may indirectly feed in improper control surface deflection, and more often than not that will in turn prevent you from getting and exporting usable data.

Remember that you can reroot your craft, add probe cores, rotate away and do all kinds of other trickery in the SPH &mdash; you don't have to save your design when analysing and exporting FAR analysis data &mdash; then simply reload the craft when you are done playing around.


### Looped calculations (Stability Derivatives)

The second way is much like the first way, but used when one speed and altitude is not enough to evaluate the performance differences between two (or more) candidate designs.

Let me illustrate by way of an example. Say I want to compare wing incidence angle to optimise sea level cruise range. An example script might look like this.

*... <!-- todo --> insert example ...*

Notice how you can reconfigure the loop parameters without leaving the SPH; you task switch away, but you leave the editor running.


### Graph export (Static Analysis)

You probably do not notice the third export option unless you look for it. When you do a static analysis AoA or Mach sweep, the most recent graph data is saved to "AoASweepData.m" or "MachSweepData.m" respectively. Only the latest data is kept (the files are overwritten).

The exported values are in human readable M-file format. Once auto-exported you can easily access the graph data. Say you simply want to plot the L/D curve yourself.

*... <!-- todo --> insert script and images ...*


### Table export (Static Analysis)

The final (and newest) of the four ways to export FAR analysis data is the button labelled "Run Export Sweep" on the 'Static Analysis' page. This button lets you calculate Cl, Cd and Cm for a range of AoAs and Mach numbers. The results are stored as semicolon separated values in the file "StaticAnalysisSweepDataExport.txt". The file is overwritten every time the button is used.

This export method is useful if you want to use a spreadsheet or other such tool later on.

*... <!-- todo --> insert graph and/or image of a spreadsheet ...*
