Welcome to the FRC-QuakeC wiki!
===============================

The most important thing, which you're probably looking for, is how to write QuakeC. I don't have a tutorial here, but you can read online and also read the Xonotic source code. That's how I learned.

Once you know QuakeC, you probably want to know how this code works. You'll probably want to read documentation on the QuakeC equivalents of WPILib classes, the builtins provided, and how to create your own user program. Well, the documentation for QuakeC classes is right below. Any entries that are links have a page.

- VM Builtins
- WPILib QuakeC API
- How to write a User Program

If you've made it this far, you might want to learn about how the VM itself actually works. At it's core, this is KrimZon's QuakeC VM. I've setup the Robot.cpp file to create a VM and call the appropriate functions. I also have a builtins.cpp file which handles defining all the builtin functions that are declared in builtins.qh.