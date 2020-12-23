# there are two classes explains here 

## the first one is geoLocation
this class represents real place's locations.
### there is list of functions we used:
 - the constructors:
   - 1. 3 dimentional constructor
   - 2. 2 dimentional constructor
   - 3. copy constructor
 - three functions to get the coordinates of the location:
   - 1. 'x()'
   - 2. 'y()'
   - 3. 'z()' 
 - the function 'distance' Calculates the distance from the position of the object to the position we got in the function. 
   it returns the distance between the two locations.
 - the function 'equals' checks whether the position of the location is equal to what we got in the function.
 - the function 'hashCode' sets this information in hash order.

## the second one is nodeData
this class represents real vertex on the graph.
### there is list of functions we used:
	 * the function getKey returns the key (id) associated with this node. 
	 * the function getLocation returns the location of this node, if none return null. 
	 * the function setLocation allows changing this node's location.
	 * the function getWeight returns the weight associated with this node.
	 * the function setWeight allows changing this node's weight.
	 * the function getInfo returns the remark (meta data) associated with this node.
	 * the function setInfo  allows changing the remark (meta data) associated with this node.
	 * the function 'setTag' and 'getTag' allows setting or getting the "tag" value for temporal marking an node.

  