Installing node dependencies locally is a BAD thing. This guide will show you how to.

Install node at https://nodejs.org/en/

Check your correct version after installation by going into your Spring Tools Suite [Insert IDE here]/BAM/src/test (this will be our root); open the terminal at the location (see figure below)
![](http://i.imgur.com/vOWyKCa.png)

You should see this:
![](http://i.imgur.com/dNfFoy1.png)

From this point forward, always make sure to have have the terminal open in this **root **location, enter the following commands (in order).
npm –version

![](http://i.imgur.com/QVjwRAB.png)

npm init –yes

npm install angular --save

npm install karma --save-dev

npm install karma-jasmine karma-chrome-launcher jasmine-core --save-dev

npm install -g karma-cli (allows us to run ‘karma start’ in the cmd and from any location)

npm install angular-drag-and-drop-lists --save-dev

npm install angular-mocks --save-dev

npm install angular-route --save-dev

npm install angulartics --save-dev

npm install angulartics-google-analytics --save-dev

In your root directory you should see this folder structure:

![](http://i.imgur.com/P9Y5kXK.png)

Notes: All Tests must go in the js folder (we are mainly concerned with unit testing *.js code) under the tests.

# Anatomy of a SpecRunner.html

![](http://i.imgur.com/TMVkfG1.png)

[ll. 3 – 10] npm node modules, our testing-dependencies, must be linked properly by referencing them in this manner.

[ll. 13 – 14] JavaScript files that you are testing must be linked properly by referencing them in this manner.

[ll. 16 – 18] Test Cases that you write must be linked properly by referencing them in this manner. 

karma.conf.js

The karma.conf.js file is full of useful comments, please make sure to read through it to better understand its function. 

Whatever dependencies you are using—mocking, stubbing, or testing—must be properly loaded into the browser that you are executing your test cases against.

![](http://i.imgur.com/lRHYhJS.png)

To start karma, you simply type karma start in the root location in the terminal. To stop karma you have to interrupt it (Ctrl + C).


