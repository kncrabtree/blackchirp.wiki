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

[![BlackChirp menu](images/bc-menu-toolbar.png)](images/bc-menu-toolbar.png)

## Acquisition menu

* **Start Experiment**: Launches a wizard that allows the user to configure and initiate an acquisition session.
This action is only available if all hardware has connected successfully and if there is no currently ongoing acquisition.
More information on this topic can be found on [Starting an Experiment](Starting-an-Experiment).
* **Quick Experiment**: Start an experiment using the same settings as the previous experiment.
This action is only available if at least one experiment has already been performed since the program started, and other conditions for starting an experiment are met.
* **Start Sequence**: Begin a series of identical experiments one after another, with an optional delay between them.
* **Pause**: Temporarily suspend an ongoing acquisition.
Any FIDs acquired while the acquisition is paused will be ignored, and no other parts of the experiment (e.g., LIF) will advance.
* **Resume**: Resume a paused acquisition.
* **Abort**: Abort an ongoing acquisition.
Note that aborting an acquisition is not necessarily an error: aborting is the only way to terminate a "Forever" experiment or a "Peak Up" session.
* **Export Experiment**: Write the last experiment to an ASCII format.
More information on the output format can be found at [BlackChirp Data Files](BlackChirp-Data-Files).
* **Export Batch**: Export multiple experiments to ASCII.
The user can enter any combination of numbers and ranges, with individal entries separated by a comma and ranges by a dash.
For example, 3, 6-10, 12, 14 would export experiments 3, 6, 7, 8, 9, 10, 12, and 14.

## Hardware menu

* **Sleep**: Puts the program into or out of standby mode.
Each HardwareObject may implement a sleep() function that will disable a certain aspect of its functionality until it is awakened.
For instance, a FlowController object may turn off all of its flow channels to prevent gas from flowing, and a PulseGenerator may stop generating pulses.
* **Communication**: Configure and test communication for TCP, RS232, and GPIB instrments.
If a communication problem occurs, it is often sufficient to simply open this menu and test the connection to the offending device to reset it and re-enable the program.
* **Test all connections**: Tests communication to all devices associated with the program.
* **IO Board**: A dialog that allows configuration settings to be made if an analog/digital I/O board is used with the program for recording auxiliary data.
* **Rf Configuration**: Configure settings related to the microwave upconversion and downconversion chains.
For more information, see the section on [Rf Configuration](Installation-and-Configuration#rf-configuration) in the Installation and Configuration page.

## View menu

Most of the items in the View menu simply refocus the program on the corresponding tab.
However, there are some exceptions:

* **Tracking>Autoscale All**: Resets all plots on the tracking tab to their default axis ranges.
* **Num Graphs**: Change the nunmber of graphs displayed on the tracking tab.
* **View Experiment**: Launches a window that shows data from a past experiment.
From this dialog, you can also resolve snapshots and perform an ASCII export.

# Left Sidebar

[![Left Sidebar](images/bc-left-panel.png)](images/bc-left-panel.png)

* **Expt**: Shows the number of either the _ongoing_ or  _last completed_ experiment, depending on whether an acquisition is active.
* **TX**: The current oscillator frequency for the upconversion chain (controlled in the [Rf Configuration menu](Installation-and-Configuration#rf-configuration)).
* **RCVR**: The current oscillator frequency for the downconversion chain (also controlled in the [Rf Configuration menu](Installation-and-Configuration#rf-configuration)).
* **Flow Status box**: Shows the most recently measured manifold pressure and gas flow rates, if connected to an actual flow control unit.
If a virtual control unit is used, this displays the values entered on the [control tab](#control).
The LED next to the pressure indicates whether pressure PID control is enabled, and the LED next to each channel indicates whether gas flow is enabled on that channel.
* **Pulse Configuration box**: Indicates which pulse generator channels are currently active.
* **FTMW Progress**: During an ongoing acquisition that involves CP-FTMW spectroscopy, this bar shows an indication of the CP-FTMW experiment progress.
During a "Forever" experiment, this will show a busy progress bar, and during a "Peak Up" session, this will show progress toward filling the number of shots requested in the rolling average.
* **LIF Progress**: During an ongoing acquisition that involves LIF, this bar shows an indication of the LIF experiment progress.

# Control

# CP-FTMW

# LIF

# Tracking

# Log
