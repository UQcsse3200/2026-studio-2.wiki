# Text Boxes

## Introduction
This is the wiki for the text boxes and everything related to displaying text on screen
## Debug/Testing Commands:
Load up the game, press the key to open theterminal, sould be F1, then type any of the following commands
- "textbox"
- "textNewPos"
- "textFromFile"
- "textFromFileNewPos"

### Text
This is a class that needs to be instantiated and not null.
This class is a container for the text to be displayed on screen.
The class can be instantiated in 2 different ways

1. Creating an instance of Text with a string
2. Creating an instance of Text with a file

Any file parsed into Text will be automatically converted to a string through a private method: loadContentFromFile.
There is a public method called getContent which will return the contents of the private variable "content". If "content" is empty, it will return "Error -1. Empty content variable"

Example Usage:
When copying path name, use the path from source root.
File textBoxTest = new File("source/core/src/main/com/csse3200/game/ui/terminal/textBoxTestFile");
this.message = new Text(message);
TextBox textBox = new TextBox(message, lifetime, xPos, yPos);

### TextBox
TextBox extends Component

TextBox is a class that takes in:
- A Text object
- Lifetime -> represented as a float, the lifetime (in seconds) is the amount of time the textbox will be on screen for. A good default value already in the code is 3f.
- xPos and yPos are the respective x and y positions of the text box

The textbox class has the main function of holding an instance of a textboxDisplay

TextBox should be instatiated like any other class object and takes in specific parameters:
public TextBox(Text text, float lifetime, float xPos, float yPos)

Text colour can be updated and changed using:
public void setTextColour(Color color)
By default, the colour of text will be Color.WHITE

### TextBoxDisplay
TextBoxDisplay extends UIComponent

For all intents and purposes, this should be treated as a black box. Instantiation and configuation should be handled by the Textbox class.
Takes in values from TextBox to then create and draw a textbox to the screen.
When the text box's lifetime is up it will dispose itself and no longer be visible.

### TypewriterEffect
Currently has no uses but is/can be used as a template for future iterations