# Analyze, hack, & remix

## Part 1. Reading
Read chapter 2 of the [Nature of Code](http://natureofcode.com/book/chapter-2-forces/) or watch the [videos](https://vimeo.com/channels/natureofcode) and study the [p5.js examples](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/tree/master/introduction).
This week's homework is inspired by NYU's creative JavaScript class. For this assignment you will be reinterpreting an interactive JavaScript piece you’ve found online.

## Part 2. Coding
Find a JavaScript project/piece online that you like, choose some part of it to reinterpret/reproduce with p5.js. This does not need to be an exact replica, but rather, think of it like pulling out some chunk, breaking it down, and using it as the basis for creating your own sketch. **Use at least one class(prototype) in your code.**

View the source of the project you've chosen using _command + option + u_ in Chrome or _command + u_ in Firefox. For Safari you must have the the “Show Develop menu in menu bar “option checked in Safari’s preferences under the advanced tab then the shortcut is _command + option + u_. 

Then, examine and analyze the JavaScript and see what pieces of the code you understand. Sometimes you will be able to find small bits of the code you can use as a basis for your sketch, although you need to create your own code, not just steal a section from someone else. For example if we view the source of http://www.patatap.com/src/main.js on line 141 we see a switch statement: 

    switch (code) {
        switch (code) {
           // Q - P
          case 81:
            index = '0,0';
            break;
          case 87:
            index = '0,1';
            break;
          case 69:
            index = '0,2';
            break;
          case 82:
            index = '0,3';
            break;
          case 84:
            index = '0,4';
            break;
          case 89:
            index = '0,5';
            break;
          case 85:
            index = '0,6';
            break;
          case 73:
            index = '0,7';
            break;
          case 79:
            index = '0,8';
            break;
          case 80:
            index = '0,9';
            break;
	// It continue to line 235..

This is the conditional that is assigning the keyboard presses to specific animations and sounds. We can do something very similar inside of a function keyPressed() or function keyTyped() in p5.js to create a new object using your prototype class and display it, trigger an animation, or any number of things. [Take a look at example 06 from this week.](https://github.com/rybotron/wnm498genart_f14/blob/gh-pages/week04/examples/06%20Animation%20Triggered/js/sketch.js)

Many things you find may be built on top of another JS library, take some time to look around these and get a sense for how the functions and structure compares to p5.js.

Some places to start looking:
* [two.js](http://jonobr1.github.io/two.js/)
* [paper.js](http://paperjs.org/)
* [raphael.js](http://raphaeljs.com/)
* [d3.js](http://d3js.org/)
* [three.js](http://threejs.org/)
* [Chrome Experiments](http://www.chromeexperiments.com)

## Submission Guidelines
* First sync the github repo by pressing the sync button in the Github app.
* Name your homework folder "lastname_week04"
* Then place your folder in the week04/homework folder of the repo and commit
* Then add your name and link to the project at the bottom of the wiki entry

## Homework Links
* Add your your name and the link to your sketch as well as a link the piece remixed
* [Ryan Jones] (https://rybotron.github.io/wnm498genart_f14/week04/homework/Jones_week4)
* [June Kim] (http://rybotron.github.io/wnm498genart_f14/week04/homework/Kim_Week04/tomatoBomb/)
* [Gianluca Martini] (http://rybotron.github.io/wnm498genart_f14//week04/homework/Martini_Week4/)
* [Alexis Britt] (http://rybotron.github.io/wnm498genart_f14/week04/homework/Britt_Week04)
* [Gilmar Lira] (http://rybotron.github.io/wnm498genart_f14//week04/homework/lira_week4/index.html)
* [Scott Brookshire] (http://rybotron.github.io/wnm498genart_f14//week04/homework/Brookshire_Week4/)
* [Sam Ojling](http://rybotron.github.io/wnm498genart_f14//week04/homework/Ojling_Week4/)

*•[Tonson Pathompongpun](http://rybotron.github.io/wnm498genart_f14/week04/homework/Pathompongpun_Week04/)