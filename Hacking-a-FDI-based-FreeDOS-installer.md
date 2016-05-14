### Hacking a FDI based FreeDOS installer USB stick

You don't feel like building your own _**FDI**_ based _**FreeDOS**_ release from scratch? You just want to add a package or two to your own USB stick? Well, here you go...

Super simple _USB stick_ package changing.

* Pick one of the directories under **FDSETUP\PACKAGES** for the default categories (**ARCHIVER**, **BASE**, **DEVEL**, **EDIT**, **EMULATOR**, **GAMES**, **NET**, **SOUND** or **UTIL**) . Or, you can even create a new one like **FDSETUP\PACKAGES\MYSTUFF**. 

* Copy your zipped up package into that directory. (If you need to know how to create a package, I suggest studying the **LBACACHE.ZIP** file) 

* Boot the _USB Stick_. 

* If _**FDI**_ launches, _exit to DOS_.

* Run: _**FDIMPLES.EXE /config**_

* Use the **TAB**/**ARROW** keys to find your package(s) and toggle their state with the **SPACE**/**ENTER** key. (**A** is install with **ALL**, **B** means it is part of **BASE** and it is always installed)

* When finished making changes, move to the **OK** button and press **ENTER**. 

* Your _USB stick_ has been permanently changed to your new package settings.