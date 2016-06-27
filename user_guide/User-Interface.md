# Contents

* [Menu Items](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#menu-items)
* [Left Sidebar](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#left-sidebar)
* [Control](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#control)
* [CP-FTMW](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#cp-ftmw)
* [LIF](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#lif)
* [Tracking](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#tracking)
* [Log](https://github.com/kncrabtree/blackchirp/wiki/user_guide/User-Interface#log)

# Menu Items

Upon starting BlackChirp, the user interface will launch and will look something like the screenshot below (note that some portions of the UI may not be visible depending on the [program configuration](Installation-and-Configuration):

[![BlackChirp UI](images/bc-control.png)](images/bc-control.png)

In the upper left part of the user interface (UI), there are three menu items, as well as a toolbar with commonly-used actions.

## Acquisition menu

* **Start Experiment**: Launches a wizard that allows the user to configure and initiate an acquisition session.
This action is only available if all hardware has connected successfully and if there is no currently ongoing acquisition.
More information on this topic can be found on [Starting an Experiment](user_guide/Starting-an-Experiment).
* **Quick Experiment**: Start an experiment using the same settings as the previous experiment.
This action is only available if at least one experiment has already been performed since the program started, and other conditions for starting an experiment are met.
* **Start Sequence**: Begin a series of identical experiments one after another, with an optional delay between them.
* **Pause**: Temporarily suspend an ongoing acquisition.
Any FIDs acquired while the acquisition is paused will be ignored, and no other parts of the experiment (e.g., LIF) will advance.
* **Resume**: Resume a paused acquisition.
* **Abort**: Abort an ongoing acquisition.
Note that aborting an acquisition is not necessarily an error: aborting is the only way to terminate a "Forever" experiment or a "Peak Up" session.
* **Export Experiment**: Write the last experiment to an ASCII format.
More information on the output format can be found at [BlackChirp Data Files](user_guide/BlackChirp-Data-Files).
* **Export Batch**: Export multiple experiments to ASCII.
The user can enter any combination of numbers and ranges, with individal entries separated by a comma and ranges by a dash.
For example, 3, 6-10, 12, 14 would export experiments 3, 6, 7, 8, 9, 10, 12, and 14.

## Hardware menu

# Left Sidebar

# Control

# CP-FTMW

# LIF

# Tracking

# Log
