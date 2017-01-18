![Compensation nodes](https://github.com/AaronNHart/Inflor/blob/master/wiki/First-Tutorial/Compensation/compensation_overview.PNG)

Compensation in Inflor is usually a 2 step process. First either choose an existing matrix or create one. Finally apply that matrix to a set of FCS Files.  Compensation Matricies in Inflor are stored in a dedicated KNIME Port Type denoted by a pink box.  This special port holds the names of the input and output dimensions as well as the individual spillover values.  Matrix source nodes will create a valid port on execution (right side of the node) while matrix consumer nodes will use a Compensation Matrix port as an input (left side of the node).

![Compensation workflow snippet](https://raw.githubusercontent.com/AaronNHart/Inflor/8f089efa3382ba8a338d6cf4ff767587c13350ea/wiki/First-Tutorial/Compensation/comp_workflow.png)


##Matrix sources
There are several ways to generate a compensation matrix in Inflor.  

1. Import from the Header of an FCS File
2. Import from a mtx created by FlowJo
3. Calculate new matrix from controls

In this tutorial we will use the 2nd option. 

###Importing a matrix from FlowJo 
* If you haven't done so already, download the data (including the matrix text file linked in the first part of this tutorial. 
* Drag the node _Read Compensation (FlowJo mtx)_ from the Node Repository to you workflow. 
* Configure the node to point at the file "compMatrix.txt"
* Execute the node.  

These operations will attempt to import a compensation matrix assuming it has been exported as a text file from FlowJo.  If the execution is succelfull, the traffic light will proceed to the green stat (far right) and the matrix is ready for subsequent use. 

##Applying a compensation matrix to some FCS Files. 
* Drag the node **_Apply Compensation_** from the Node Repository to you workflow. 
* Connect the out port of your **_Read Compensation_** node to the matching import of the **_Apply Compensation_** node.
* Read in some data files as per the [previous section]()
* Connect the out port of the **_Read FCS_** node to the remaining input port of the **_Apply Compensation_** node. 
* Execute the **_Apply Compensation_** node.  
