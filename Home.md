Easystroke
==========

Easystroke is a gesture-recognition application for X11. Gestures or
strokes are movements that you make with you mouse (or your pen, finger
etc.) while holding down a specific mouse button. Easystroke will
execute certain actions if it recognizes the stroke; currently
easystroke can emulate key presses, execute shell commands, hold down
modifiers and emulate a scroll wheel. The program was designed with
Tablet PCs in mind and can be used effectively even without access to a
keyboard. Easystroke tries to provide an intuitive and efficient user
interface, while at the same time being highly configurable and offering
many advanced features.

News
----

-   [2009-07-05] Released 0.4.7 This release adds a workaround an (1.6)
    X server bug causing problems with vertical gestures on some
    devices.
-   [2009-06-16] Released 0.4.6 This release adds Russian translations
    and works around two issues on karmic and amd64 arch.
-   [2009-06-01] Released 0.4.5 This release fixes one crash-bug and add
    Chinese translations.
-   [2009-05-12] Released 0.4.4 This fixes two annoying bugs in 0.4.3
-   [2009-05-09] Released 0.4.3 This is mostly a bugfix release, but it
    also improves drag-and-drop behavior
-   [2009-05-09] Released 0.4.2 This is a bugfix-only version of 0.4.3
    that I accidentally uploaded, please ignore.
-   [2009-03-16] Released 0.4.1.1 This is a bugfix release.
-   [2009-02-20] Released 0.4.1 This release introduces a new
    stroke-matching algorithm, adds click-and-hold gestures and contains
    various bug fixes.
-   [2009-02-06] Released 0.4.0 This version adds support for the
    upcoming X Server 1.6, comes with Czech, German, Italian and Spanish
    translations and makes it possible to use multiple gesture buttons.
-   [2008-12-22] Released 0.3.1 We now have a much better method for
    drawing strokes on composited desktops, but this release also
    contains a few bugfixes and an option to autostart the program.
-   [2008-11-07] Released 0.3.0 This release introduces many new
    features, most notably application-dependent gestures. See the
    [changelog](http://github.com/thjaeger/easystroke/tree/master%2Fchangelog?raw=true "wikilink")
    for details
-   [2008-09-18] Released 0.2.2.1 This is a bug fix release, resolving a
    few minor issues.
-   [2008-08-17] Released 0.2.2 This version features improved visual
    feedback, configurable gesture timeout, better pointer tracking and
    many minor improvements.
-   [2008-08-06] Released 0.2.1.1. This just adds license information to
    the source files in order to facilitate Ubuntu packaging. An update
    is not necessary.
-   [2008-08-03] Released 0.2.1, correcting some silly Makefile
    mistakes.
-   [2008-08-03] Released 0.2.0. This version contains many
    tablet-related improvements and introduces
    [FeatureAdvancedGestures](FeatureAdvancedGestures "wikilink").
    Please allow a few days for the documentation to be updated to the
    current version.
-   [2008-06-22] Released 0.1.2. Fixes a few minor UI glitches.
-   [2008-06-19] Released 0.1.1. This version introduces
    [FeatureClickDuringStroke](FeatureClickDuringStroke "wikilink"),
    which allows you to emulate a mouse click by clicking a second
    button during a stroke (which can essentially turn a one-button
    tablet pen into three-button mouse).
-   [2008-06-14] Released 0.1. This is first public release.

Download
--------

Releases can be found on the [sourceforge download
page](http://sourceforge.net/project/showfiles.php?group_id=229797 "wikilink").
See the [Build Instructions](BuildInstructions "wikilink") to learn how
to build easystroke from source or see below if there are pre-built
packages available for your distribution.

### Ubuntu

You can find i386 and amd64 .debs for Ubuntu Jaunty, Intrepid and Hardy
on the [sourceforge download
page](http://sourceforge.net/project/showfiles.php?group_id=229797 "wikilink").
These packages are also available through the easystroke Lauchpad PPA.
Just add the following two lines to your /etc/apt/sources.list file
(replace jaunty with the verion of ubuntu that you're running).
```
http://ppa.launchpad.net/easystroke/ppa/ubuntu jaunty main deb-src
http://ppa.launchpad.net/easystroke/ppa/ubuntu jaunty main
```

### OpenSUSE

Javier Llorente has made packages for OpenSUSE 11.1 available through
the openSUSE Build Service, which can be found
[here](http://software.opensuse.org/search?baseproject=openSUSE%3A11.1&p=1&q=easystroke "wikilink").
There's also a [one-click install
link](http://software.opensuse.org/ymp/home:javierllorente/openSUSE_11.1/easystroke.ymp "wikilink").

### XI 2

Notice that all released versions of easystroke are incompatible with
XInput 2.0 as implemented in current xserver git master. An XI2
implementation is available only through git at this point: it lives on
the xi2 branch. Note that this branch is still subject to frequent
rebasing.

Development
-----------

You fetch the [latest development
tree](http://github.com/thjaeger/easystroke/tree/master "wikilink")
using git:
```sh
git clone git://github.com/thjaeger/easystroke.git
```

Documentation
-------------

[Documentation](Documentation "wikilink")

[Tips & Tricks](TipsAndTricks "wikilink")

[Build Instructions](BuildInstructions "wikilink")

Easystroke is distributed under the [ISC
License](http://github.com/thjaeger/easystroke/tree/master%2FLICENSE?raw=true "wikilink").

How can I help out?
-------------------

If you encounter any bugs or problems with easystroke, please report
them (preferably on the [sourceforge
tracker](https://sourceforge.net/tracker/?group_id=229797&atid=1078454 "wikilink").
Feature suggestions are also welcome, but note that I only have limited
time to implement new features (usually, changes in the X server are
enough to keep me busy).

The easystroke website is a wiki that anyone can edit (with the
exception of the front page). Please feel free to add any information
(tutorials, documentation, etc.) that might be interesting to other
users. Work on the [Documentation](Documentation "wikilink") page is
especially appreciated, I don't have the time and patience to keep it up
to date.

To find out how to translate easystroke into your native language, see
[Translations](Translations "wikilink").

Author
------

Easystroke is being developed by [Tom
Jaeger](mailto:Tom%20Jaeger%20%3CThJaeger@gmail.com%3E "wikilink").
Comments, suggestions, bug reports, patches and criticism are very
welcome!