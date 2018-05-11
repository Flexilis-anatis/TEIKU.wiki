<h2>TEIKU Class: gui::Image</h2>
<h6>Last Updated: 10/05/2018</h6>

An overview of the `gui::Image` class. File: <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/File:-source-gui-image.cpp-image.h">source/gui/image.h</a>.

***

<a href="https://github.com/RubberDuckyMaster/TEIKU/blob/master/source/gui/image.h">Check the header files for documentation on every method and property.<br><br>
![DocCapture](https://github.com/RubberDuckyMaster/test-repo/blob/master/Doc.%20Capture.PNG)</a>
<br>

***

The `gui::Image` class, henceforth referred to as the `Image` class, contains the basic implementation for displaying images. It is the child of the <a href="https://github.com/RubberDuckyMaster/TEIKU/wiki/Class:-gui::Item">`gui::Item`</a> class.


It is an extremely simple non-abstract class. The only thing it extends upon from it's parent is the ability to load images. To display, use it's parent classes method `gui::Item::display()`.