# QtJSBSim

QtJSBSim is a Qt-based front end for the JSBSim flight dynamics model.  The QtJSBSim GUI interface handles keyboard, mouse and joystick inputs and passes them to an instance of JSBSim over a UDP socket connection.  The state variables from JSBSim are then passed back to QtJSBSim over another UDP socket, and these are displayed on the QtJSBSim control panel.  Here's a diagram of the operation:


![the qtjsbsim operation](http://www.daveshangar.org/qtjsbsim/QtJSBSim-001.jpeg)


