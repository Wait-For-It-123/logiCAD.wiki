This page explains the purpose and flow of GUI.java

The GUI class for LogiCAD powers all visual elements and handles all user interaction. It uses Java Swing for the core graphics library. 

**Important Variables:** 
1. circuitElementButtonClicked
   1. This holds the the value of which gate button has been clicked. The values are held as constants which are enumerated as -1 through 12. You will find these at eh top of the GUI class.

2. optionsButtons
   1. This holds the value of the which option button has been clicked. The values are held in the same manner as the gate buttons. These can be found just below the gate button constants.

3. Gate Constants (Special Cases)
   1. INVALID = -1: Invalid is the state in which no button has been selected and no action will be performed 
      when clicking in the workspace.
   1. 