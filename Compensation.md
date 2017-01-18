![Compensation nodes](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Compensation/compensation_overview.PNG)

Compensation in Inflor is usually a 2 step process. First either choose an existing matrix or create one. Finally apply that matrix to a set of FCS Files.  Compensation Matricies in Inflor are stored in a dedicated KNIME Port Type denoted by a pink box.  This special port holds the names of the input and output dimensions as well as the individual spillover values.  Matrix source nodes will create a valid port on execution (right side of the node) while matrix consumer nodes will use a Compensation Matrix port as an input (left side of the node).

![Compensation workflow snippet](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Compensation/comp_workflow.png)


##Matrix sources
There are currently 3 ways to generate a compensation matrix in Inflor.  These are listed below.

#### Import from the Header of an FCS File
If data was properly compensated during acquisition and exported as in a FCSv3.0+ format, you can import that matrix from the header of your data file into Inflor rather than calculate the matrix a second time from controls.  This approach has the advantage that the matrix you use for analysis is identical to that used during acquisition thereby eliminating one potential source of error.  Additionally, importing a matrix is a simple operation so if you are looking to automate analysis this approach is the easiest to adapt into a reusable pipeline. 



#### Import from a mtx created by FlowJo 
In FlowJo's .jo workspace files it is possible export a compensation matrix. This is very handy for reproducing the results of an analysis if the compensation controls are no longer available.  Exporting a matrix file from FlowJo is beyond the scope of this tutorial, but conveniently one is available as a part of our tutorial data set.

####Calculate new matrix from controls


##Applying a matrix to new data. 