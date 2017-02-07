![Transformation nodes](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Tranformation/transformation_overview.PNG)

Finding the right display transformation for a fcm experiment is an important step in any analysis. The [logicle display transformation as described by Parks, Roederer and Moore](https://www.ncbi.nlm.nih.gov/pubmed/16604519) provides a useful compromise between traditional linear and log display modes by being non-asymptotic for low magnitude values and also providing display compression for high magnitude values similar to a log function.  

Inflor seeks to make the transformation process very simple by quickly generating optimal logicle display transformations for all fluorescence dimensions in a set of FCS Files. 

* Connect the Create Transforms node to your workflow, usually after the [Apply Compensation]() node. 
* Configure the node to point at the column containing your FCS data. 
* If you have pre-gated to a reference population, you may select this subset from the drop-down.  Subsequent optimizations will be based on this selection.  
![Transformation workflow dialog](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_dialog.png)
_Tip!_ Use this option if you have excessive debris, RBCs, or the subset of cells you are primarily interested in is relatively rare. 
* Close the node dialog and execute the node. 

##Results
This node produces 2 output ports.  The first port contains your input data with an optimized set of display transformations. For each dimension in your input FCS Frame, there is a preferred transformation that has been optimized against the entire data set. Transform details for each dimension are listed in the fcs frame summary in each table cell. 

The 2nd output port contains a summary of the resulting transformations including the numeric parameters for each transform as well as a summary plot that shows the file by file result of the optimization process. 

![Transformation workflow results](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_workflow.png)





![Transformation output summary](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_summary_output.png)
