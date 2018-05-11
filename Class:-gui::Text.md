<h2>TEIKU Class: gui::Text</h2>
<h6>Last Updated: 09/05/2018</h6>

An overview of the `gui::Text` class. File: <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/File:-source-gui-text.cpp-text.h">source/gui/text.h</a>

***

<a href="https://github.com/RubberDuckyMaster/TEIKU/blob/master/source/gui/text.h">Check the header files for documentation on every method and property.<br><br>
![DocCapture](https://github.com/RubberDuckyMaster/test-repo/blob/master/Doc.%20Capture.PNG)</a>
<br>

***

The `gui::Text` class, henceforth referred to as the `Text` class, contains the basic implementation for displaying text. It is the child of the <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/Class:-gui::Item">`gui::Item`</a> class.


It is a non-abstract class, having implemented all abstract parts of it's parent, and contains a simple text rendering system with an optional background (off by default). Centers text automatically.


To set the background color, use the method `Text::setRectColor(sf::Color)` (also accepts RGBA codes, with alpha defaulting to 255). Likewise, use the method `Text::setTextColor(sf::Color)` (again, accepts RGBA and defaults alpha to 255) to set the font color.


To display, simply call the `Text::display()` method. It will automatically center the text for you and draw it to the screen.