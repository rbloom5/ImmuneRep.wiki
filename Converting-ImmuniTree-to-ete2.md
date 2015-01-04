convert_immunitree_to_ete2 takes as input the "node-based tree representation" .txt output file when you run ImmuniTree and then converts it to a Tree() object found in the package ete2. 

You need to install ete2, which easily installs from pip. 

Here's how you call it

Your_tree_variable = convert_immunitree_to_ete2(filelocation.txt)

The documentation for ete2 is great, so I highly recommend learning about the Tree() object and how to manipulate it here. http://pythonhosted.org/ete2/tutorial/tutorial_trees.html

The features from ImmuniTree have been added like this

node_of_interest.node_size   gives the frequency of appearance of that clone as an int
node_of_interest.mutations   gives the specific mutations from the parent of that clone
node_of_interest.sequence    gives a biopython Seq object of the clone in nt

more to come...