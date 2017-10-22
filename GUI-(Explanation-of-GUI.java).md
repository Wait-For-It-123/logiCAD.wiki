This page explains the purpose and flow of GUI.java

The GUI class for LogiCAD powers all visual elements and handles all user interaction. It uses Java Swing for the core graphics library. 

**Important Variables:** 
1. circuitElementButtonClicked
   1. This holds the the value of which gate button has been clicked. The values are held as constants which are 
      enumerated as -1 through 12. You will find these at eh top of the GUI class.

2. optionsButtons
   1. This holds the value of the which option button has been clicked. It is defaulted to INVALID so no 
      particular action is taken when clicking in the workspace. The values are held in the same manner as the 
      gate buttons. These can be found just below the gate button constants.

3. Gate Constants (Special Cases)
   1. INVALID = -1: Invalid is the state in which no button has been selected and no action will be performed 
      when clicking in the workspace.
   1. INPUT_LOGIC_0/1 = 7/8: The logic input can be either 0 or 1 and there are images to reflect that. If it is 
      a 0 the state will be set to 7 and if a 1, 8.
   1. OUTPUT_LOGIC_0/1/X = 10/11/12: These behave in the same way as the inputs. If the output in the circuit is 
      a 0/1 the appropriate state/image is set/displayed. The X state is for an incomplete circuit/dangling 
      wires and will be displayed if evaluate finds these.

**Class Structure:**<br>
The class structure of this java file is a little...terrible. The main class is the GUI class which has one method, run. Inside run is all of the gui functionality. To get our workspace running as you see it we borrowed code containing the ScrollDemo2 class which itself contains the DrawingPane class. Each serve their purpose in this mess of a GUI.

**GUI:**<br>
This class holds all gui elements and is responsible for all gui interaction.
 
**ScrollDemo2:** extends JPanel implements MouseListener<br>
This class is from the borrowed code. This class creates a JScrollPane which contains a JPanel of type DrawingPane which is the main workspace for the application. Each interaction in this gui requires 2 clicks. the first is on the button of the action you wish to perform and the second is in the workspace to perform the action. The second click requires a second MouseListener for the workspace. The ArrayList of images to be used in the workspace is initialized in the InitializeImageContainer method. In this class we prevent two circuit elements from being placed too close together.

**ImageCoordAndType:**<br>
This class holds the circuit element type, corresponding image, center coordinates, upper left coordinates, and buffer coordinates. This object tells the workspace what image to show when a circuit element is placed and gives the bounds (in pixels) of the displayed image. It also has the buffer space around the image in which no other image can be placed. The image bounds are used for circuit element selection for performing operations such as connect and delete.

**DrawingPane:** extends JPanel<br>
The paintComponent method has been overridden with our own code. This method is run anytime a change is made in the application. It first clears the screen and then draws all circuit elements and wires in the workspace. to show any changes made. 
