[Analysis Nodes]()

While analysis via manual gating is not a primary motivation behind this project, it is still the main way that cell subsets are described in the literature and is an important tool for analysis method validation as well as a way for users to become familiar with a data set. 

Inflor uses a hybrid gating method that falls somewhere in between the hierarchical gating as seen in tools such as FlowJo and Diva, and more old school software like CellQuest.  For convenience, gates are drawn in the UI in a hierarchical manner, but the gates themselves are applied to the ungated FCS Frame while retaining a memory of their tree structure.  The benefit of this approach is that gates can be re-combined after they have been drawn very quickly without needing to access the listmode data. The end result is very fast boolean gate analysis for cytokines that scales much better than a purely hierarchical system can manage, especially when dealing with many input dimensions. 

Inflor currently supports only 2 gate type, rectangle gates and polygon gates. 