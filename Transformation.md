![Transformation nodes](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Tranformation/transformation_overview.PNG)

Finding the right display transformation for a fcm experiment is an important step in any analysis. The [logicle display transformation as described by Parks, Roederer and Moore](https://www.ncbi.nlm.nih.gov/pubmed/16604519) provides a useful compromise between traditional linear and log display modes by being non-asymtotic for low magnitude values and also providing display compression for high magnitude values similar to a log function.  

Inflor seeks to make the transformation process very simple by quickly generating optimal logicle display transformations for all fluoresence dimensions in a set of FCS Files. 

* Connect the Create Transforms node to your workflow, usually after the [Apply Compensation]() node. 
* Configure the node to point at the column containing your FCS data. 
* If you have pre-gated to a reference population, you may select this subset from the dropdown.  Subsequent optimizations will be based on this selection.  _note:_ Use this option if you have excessive debris, RBCs, or the subset of cells you are primarily interested in is relatively rare. 

![Transformation workflow snippet](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_workflow.png)



![Transformation workflow dialog](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_dialog.png)

![Transformation output summary](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Transformation/transform_summary_output.png)
