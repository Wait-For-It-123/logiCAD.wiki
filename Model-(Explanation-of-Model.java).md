### This page explains various important methods and variables that exist within Model.java file / class definition.

Important Variables:

`private ArrayList<Object> workspaceElements` -- Holds the circuit element objects.  

*Important Note: this ArrayList holds objects of type `Object`.  Because every class in Java is a child of class Object, any type of object can be added to workspaceElements; however, for our use, only objects of type andGate, orGate, xorGate, xnorGae, notGate, norGate, nandGate (note: all of these previous types inherit from abstract class Gate), Input, or Output are stored within.  This was not the best design decision, because when accessing any object already inside of workspaceElements, you first need to determine what type of object you are dealing with.  To make this check, you should use the `instanceof` operator.  For example, the following code accesses the 0th element in workspaceElements, then the if else block determines whether the object is of type Gate, Input or Output:

                    Object obj = workspaceElements.get(0);
			if(obj instanceof Gate) {
				// do something
			}
			else if(obj instanceof Input) {
				// do something else
			}
			else if(obj instanceof Output) {
				// do something else
			}







Important Methods:<br>
`public void removeCircuitElementHelper(String id)` -- removes circuit element whose id matches argument id
<br><br>

`public String createandAddCircuitElement(int type)` -- Makes an object according to int value and returns its id. See code for int value to object correspondences.
<br><br>

`public void removeCircuitElement(Object element)` -- removes element from workspaceElements
<br><br>

`public int makeCircuitConnection(Object parent, Object child)` -- makes connection between a parent circuit element and child circuit element. Returns an int corresponding to type or connection made or error code if the connection was unsuccessful.
<br><br>

`private void propagateFamilyTreeToAllChildren(Gate childGate)' -- the ancestors of childGate are added to the family trees of all of its children.  For example, if childGate's parent is and5, now childGate's children will know they are related to and5 as well.
<br><br>

`public boolean evaluateCircuitNetwork()` -- Propagates input value signals from Inputs through the entire network and updates the output values.  Will return a true if successful and false if the circuit is not fully connected (if there are "dangling wires" somewhere).
<br><br>

`public static boolean areListsEqual(ArrayList<Integer> list1, ArrayList<Integer> list2)` -- compares two lists to see if they are the same.
<br><br>

`public String addObjectToWorkspace(Object obj)' -- adds obj to workspaceElements, assigns it an id, and returns its id. 
<br><br>

The following methods are used to print information to the console for debugging:
`public void printAllInputsAndValues()`
`public String allInputsAndValuesToString()`









