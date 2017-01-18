There are currently 3 fcs file readers that are included as part of Inflor. They function similarly and differ primarily in the type of output generated.  The most commonly used node is [Read FCS Files] (https://github.com/AaronNHart/Inflor/wiki/Node:-Read-FCS-Files).  This node reads a set of files from a folder into an FCS Frame column in a new KNIME table.  This node would be used to read all of the files from an experiment for later compensation, transformation and analysis.  So let's give it a try!

* Download the data for this tutorial [here](https://github.com/AaronNHart/Inflor/tree/master/wiki/First-Tutorial/data)
* Search the node repository for the Read FCS Files node.
* Drag it into a new workflow.

![Read FCS Files](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Reading-Data/read_fcs_files.png)

* Open the configuration dialog for this node with either Right Click > _Configure_ or by double clicking on the node.
* The only option is a folder chooser.  Point this at a folder containing FCS Files.
* click OK.
  
![The configuration dialog - easy!](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Reading-Data/read_fcs_dialog.png)

The traffic light for the node should turn yellow.  This means that the node is ready to run.  

* Right click > _Execute_ to start the node's execution.  

Once the node has read all of the files, the traffic light will turn from yellow to green meaning the data has been read into the Inflor native data structures and is ready for the next steps.  

* Right click > _FCS Table_ will open up a view of the read FCS files showing you a few important keyword values.  The _Properties_ tab will show you the complete header information for all read files.

![The result](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Reading-Data/read_fcs_results.png)