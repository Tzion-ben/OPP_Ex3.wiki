_This class represent game GUI of game that based on directional graph, on the edges  have a fruits and robots and the robots competing between them on hoe will eat more fruits , every fruit gut a grade(value).
The class represent a manually ant automatically games , depend on the chose of the user Another small thing that this class create , this class take the samples for the KML file, for the KML_Logger class._

## Explanation of the Methods:
- drawPicture:  take the name of the picture of the earth to put at the canvas.
- GraphInit:  this method is take the string with the details of the specific graph and make from it the graph at the DGraph class with the method that create a graph from JSONString and then send the graph to draw the nodes and the edges.
- drawNodes: this method drawing all the vertices of the graph.
- drawEdges:  this method is drawing all the edges of the graph.
- drawFruit: this method puts the fruits and the robbots at the first tome near to the fruits. 
- drawRobbots: draw all the robots at the first time.
- drawTime:  this method draw the time on the screen
- setRangeScale:  this method gets the graph nodes and calculating the range of the X and Y axis.
- manuallyGameManger:  the manually game manger , puts the first robots at the chosen vertices, and send them to draw the robots and activate the manually Game.
- manuallyGame: this method is activate the manually game with all the drawing mehtods and the thread, and in the end it print out the scores of all the robots.
- automaticallyGameManger: the automatically game manger , puts the first robots at the chosen vertices with the logical algorithm at the gameLogicaly class and send them to draw the robots and activate the manually Game.
- automaticallyGame: this method is activate the automatically game with all the drawing methods and the thread, and in the end it print out the scores of all the robots.
- setPalceMarks:  this method make a samples of placemarks by KML_Logger class to create with the the KML file of the specific level.
- setIcons:  this method create all the icons of the robots and the fruit for the KML file and sets the fruit id that will be used at the KML file.
- chooserGame:  this method is about to let the user decide if he want to play automatically or manually,have to write 0 to automatically or 1 to manually, and if he put other number it will run again until he press 0 o 1.
- chooseLevel: this method is let to the user to choose the level of the game that he want to play.
- initKMLfile: this method use the KML_Logger class to create the KML file with all the details that was collected until now: it include all the placemarks and the  icons.
-ExceptionOFGAME:  This private method is works only if there is some Exception, and this method allows to the user start the again with new GUI all the GUI will be new and let the user play again	
