## TEIKU Class: gui::Text
###### Last Updated: 09/05/2018

An overview of the `gui::Text` class. File: [source/gui/text.h](https://github.com/RubberDuckyMaster/TEIKU/wiki/File:-source-gui-text.cpp-text.h)

***

[Check the header files for documentation on every method and property.<br><br>![code pic]</a>][source code]

***

The `gui::Text` class, henceforth referred to as the `Text` class, contains the basic implementation for displaying text. It is the child of the <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/Class:-gui::Item">`gui::Item`</a> class.

<br>

It is a non-abstract class, and contains a simple text rendering system with an optional background (off by default). It actually stores a vector of the entered text, separated by newlines so I can control the newline behavior more, because SFML lowers newlines way too much by default.

<br>

To set the background color, use the method `Text::setRectColor(sf::Color)` (also accepts RGBA codes, with alpha defaulting to 255). Note that this, if unset, will be `sf::Color(0,0,0,0)` (A.K.A. invisible).

Likewise, to set the font color, use the method `Text::setTextColor(sf::Color)` (again, accepts RGBA and defaults alpha to 255).

<br>

To change the contents of the text and recalculate everything, call `Text::setString(std::string)`. It will do... exactly what it says. It's actually what the constructor calls initially.

To display, simply call the `Text::display()` method. It will automatically center the text for you and draw it to the screen.

[code pic]: https://github.com/RubberDuckyMaster/test-repo/blob/master/Doc.%20Capture.PNG
[source code]: https://github.com/RubberDuckyMaster/TEIKU/blob/master/source/gui/text.h