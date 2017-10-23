Reviewer/Contact: Ian Wilson

The task is to write a method in Model.java that returns a String that lists all Gates, Inputs, and Outputs that currently exist in the workspace (all elements contained in the workspaceElements variable in Model.java) by type and id. The order of listing the circuit elements does not matter.
<br>
<br>
The method takes in no parameters and returns a String.  The signature for the method is:
<br>
<br>
`public String workspaceElementsToString()`
<br>
<br>
The method stub has already been created for you in Model.java.  It begins at line number: 64.
<br>
<br>
The String that you form should have the following format:
<br>
<br>
`<object type of element_0><space><id of element_0><newline>`<br>
`<object type of element_1><space><id of element_1><newline>`<br>
              `.`<br>
              `.`<br>
              `.`<br>
`<object type of element_n><space><id of element_n>`<br>
<br>
For example, if workspaceElements currently contains two andGate objects whose ids are "and0" and "and1", a single Input object whose id is "in0" and a single Output object whose id is "out0", your String could look like:
<br>
<br>
`andGate and0`<br>
`andGate and1`<br>
`Input in0`<br>
`Output out0`<br>
<br>
Alternatively, because order does NOT matter, the String could look like:
<br>
<br>
`Output out0`<br>
`andGate and1`<br>
`Input in0`<br>
`andGate and0`<br>
<br>
What DOES matter though, is that the type on any line corresponds to an id of the appropriate type.  For example, if the following pair were to be on any line of the String, the String would be incorrect (because all Input objects have an id that begins with "in" and all ids with "or" belong to orGate objects):
<br>
<br>
`Input or3`
<br>
<br>
For additional clarification on what other methods or variables do, contain, or how to use them, see the "Model (Explanation of Model.java)" page in the Wiki.  Pay careful attention to the section explaining the workspaceElements variable (at the top of the page).