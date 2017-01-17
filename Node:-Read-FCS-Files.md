###Overview
This nodes reads FCS Files into a FCS Frame column in a standard KNIME table. The FCS Frame data type in KNIME is backed by protobuf, a Google technology for very fast reading and writing from the hard disk.  Combined with the KNIME Buffered Data table this means that this node can read arbitrarily large data sets so long as each of the individual FCS files fits into memory.  Additionally, the node is multi-threaded to enable modern computers to be able to read in many files at once. 


###Ports
####Out: FCS Table
![Read FCS Files node](https://github.com/AaronNHart/Inflor/blob/master/wiki/Reading-Data/read_fcs_results.png)
This port contains all of the data as read from the selected directory.  

###Options
![Read FCS Files dialog](https://github.com/AaronNHart/Inflor/blob/master/wiki/Reading-Data/read_fcs_dialog.png)
####Directory
The folder from which to read the FCS Files.
