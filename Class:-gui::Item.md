<h2>TEIKU Class: gui::Item</h2>
<h6>Last Updated: 09/05/2018</h6>

An overview of the `gui::Item` class. File: <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/File:-source-gui-base-item.cpp-item.h">item.h</a>

***

Hint: check the header files for documention on every method and property.<br><br>
<a href="https://github.com/RubberDuckyMaster/TEIKU/blob/master/source/gui/base/item.h">![DocCapture](https://github.com/RubberDuckyMaster/test-repo/blob/master/Doc.%20Capture.PNG)</a>
<br>
<br>
<br>
&emsp;The `gui::Item` class, henceforth referred to as the `Item` class, contains the basic implementation for a rectangle based construct. It is the parent of the <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/Class:-gui::Text">`gui::Text`</a> and <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/Class:-gui::Image">`gui::Image`</a> classes.
<br>
<br>
&emsp;It is a purely abstract class, not meant to be used itself, and thus has no constructor. Children classes must  call the protected `Item::setrect(float,float,float,float)` method and give it an X, Y, width, and height. The classes getter methods for those variables –– `Item::getPos()` and `Item::getSize()` –– return an <a href="https://www.sfml-dev.org/documentation/2.0/classsf_1_1Vector2.php">`sf::Vector2f`</a> (the same as `sf::Vector2<float>`).<br>
<sup>&emsp;&emsp;Note that `Item::getSize().x` is `Item::width` and `Item::getSize().y` is `Item::height`.</sup>
<br>  
&emsp;It has six different setters, three for the X/Y and three for the width/height, all overloaded to accept a sf::Vector2f or float(s). `Item::setPos(sf::Vector2f)` (also accepts two floats) will set `Item::x` to the X element of the vector (or the first float) and `Item::y` to Y value of the vector (or the second float).
<br>
<br>
&emsp;There are also `Item::setX(sf::Vector2f)` (also accepts a float) and `Item::setY(sf::Vector2f)` (also accepts a float) methods, which just take the correct element out of the vector (X and Y respectively) and leave the other alone if given a vector. However, if given a float, they will act like normal setters.
<br>
<br>
&emsp;Now for the size setters. TL;DR: They're the same as the position setters but with `setSize` instead of `setPos`, `setWidth` instead of `setX`, and `setHeight` instead of setY.
<br>
<br>
&emsp;The main size setter, `Item::setSize(sf::Vector2f)` (also accepts two floats) will set both the width and the height. The X element of the vector (or first float) for the width, and the Y element of the vector (or second float) for the height.
<br>
<br>
&emsp;You can also edit just the width or just the height independently of each other, using the `Item::setWidth(sf::Vector2f)` (also accepts a float) and `Item::setHeight(sf::Vector2f)` (also accepts a float) methods. The `setWidth` method reads the X value of the vector (or the given float) and discards the Y value, and the `setHeight` method reads the Y value of the vector (or given float) and discards the X value.