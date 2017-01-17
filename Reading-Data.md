There are currently 3 fcs file readers that are included as part of Inflor. They function similarly and differ primarily in the type of output generated.  The most commonly used node is [Read FCS Files] ().  This node reads a set of files from a folder into an FCS Frame column in a new KNIME table.  This node would be used to read all of the files from an experiment for later compensation, transformation and analysis.  

![Read FCS Files]()

Opening the configuration dialog for this node you will find only one setting, which is to point the node at your data folder.  
![The configuration dialog - easy!]()

After choosing a folder you can click ok. The traffic light for the node should turn yellow.  This means that the node is ready to run.  Right click > _Execute_ should get the node started and once the node has read all of the files, the traffic light will turn from yellow to green meaning the data has been read into the Inflor native data structures and is ready for the next steps.  Once the light is green, Right click > _FCS Table_