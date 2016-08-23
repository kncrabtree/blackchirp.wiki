# Contents

* [Prerequisites](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#prerequisites)
* [Initial Configuration](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#initial-configuration)
    * [Customizing config.pri](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#customizable-sections-of-configpri)
    * [Program Data Storage](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#program-data-storage)
* [First Run](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#configuring-blackchirp-on-first-run)
    * [RF Configuration](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#rf-configuration)
    * [Communication Settings](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#communication-settings)

# Prerequisites

* C++11 compliant compiler (e.g., gcc 4.8+)
* Qt 5.3 or newer core, gui, network, and serialport modules and development files.
* Qwt 6.1 or newer (http://qwt.sourceforge.net/) compiled against Qt 5. Note that the Qwt binaries distributed with some Linux distributions, including openSUSE Leap 42.1, are compiled against Qt 4. Use of these binaries will cause the program to crash immediately on launch. The Qwt header files should be accessible under `<qwt6/****.h>`. A symlink named qwt6 in /usr/local/include that points to the directory containing the Qwt header files is sufficient.
* GNU Scientific Library 1.16 or newer together with a supported BLAS library. See the GSL documentation for a discussion of BLAS library options.
* Eigen3 Linear Algebra Template Library (http://eigen.tuxfamily.org/). This is a header-only library.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

# Initial configuration

Copy the file config.pri.template to config.pri. This file, which is ignored by git, can be used to configure your hardware selections, which program features are enabled, and any other compilation-related features that you require for your system. The config.pri file is processed by qmake; see the qmake documentation (http://doc.qt.io/qt-5/qmake-manual.html) for a full description additional options.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

## Customizable sections of config.pri:

`#CONFIG += gpu-cuda`: This line can be uncommented to enable GPU averaging with CUDA-capable GPUs. Note that the library files and headers required for CUDA are not included with BlackChirp, and must be obtained from NVIDIA (https://developer.nvidia.com/cuda-toolkit). See the section of config.pri titled "CUDA compiler configuration" for an example of how to automatically use the nvcc compiler to add GPU support.

`#CONFIG += nohardware`: This line can be uncommented to build the program without any external hardware support. This mode can be useful for testing or developing the software on a machine without access to a spectrometer. When activated, this mode will include a resource file with a 750k record for the FTMW oscilloscope for simulated data. However, because the program adds noise to the data, performance will be a bit slower than usual because data generation is more CPU-intensive.

`CONFIG += nolif`: If commented, LIF support will be enabled for the program. This allows for a tunable pulsed laser and auxiliary oscilloscope to be incorporated with the program.

    #-----------------------------------------
    # Library configuration
    #-----------------------------------------
    unix:!macx: LIBS += -lqwt -lgsl -lm -lgslcblas
An example of the necessary library definitions on a unix system (but not mac). See the qmake manual sections on libraries (http://doc.qt.io/qt-5/qmake-variable-reference.html#libs) and includes (http://doc.qt.io/qt-5/qmake-variable-reference.html#includepath) for more information on how to reference libraries and headers.

    #------------------------------------------------
    # The following defines select hardware implementations.
    # -----------------------------------------------

    # FTMW Oscilloscope (0 = virtual, 1 = DSA71604C, 2 = MSO72004C)
    FTMWSCOPE=1

    #AWG (0 = virtual, 1 = AWG70002A, 2 = AWG7122B)
    AWG=1

    #Synth (0 = virtual, 1 = Valon 5009, 2 = PLDROs)
    SYNTH=1

    #Pulse generator (0 = virtual, 1 = Quantum Composers 9528+, 2 = Quantum Composers 9518)
    PGEN=1
    #pulse generator channel definitions (0 = A, 1 = B, etc...)
    PGEN_GAS=0
    PGEN_AWG=1
    PGEN_XMER=2
    PGEN_LIF=3
    #num channels
    PGEN_CHANNELS=8

    #Flow Controller (0 = virtual, 1 = MKS 647C)
    FC=1
    #num channels
    FC_CHANNELS=4

    #LIF Oscilloscope (0 = virtual, 1 = DPO3012)
    LIFSCOPE=1

    #IO Board (0 = virtual, 1 = Labjack U3)
    IOBOARD=1

    #GPIB controller (0 = virtual, 1 = Prologix GPIB-LAN)
    GPIB=0
    }
In this section, you can select which implementations of different hardware devices you require. Simply use the appropriate number to indicate which implementation should be used. As new devices are implemented, the config.pri.template file will be updated to reflect the changes.

**Anytime the config.pri file is edited, the entire program must be rebuilt for changes to take effect.** If you use the Qt Creator IDE, this can be accomplished by selecting "Rebuild project." Otherwise, a "make clean" followed by "make" should suffice.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

## Program Data Storage

BlackChirp stores all of its data (with the exception of user-specific display settings) under a single directory. By default, BlackChirp is configured to use the directory /home/data on UNIX systems and C:\data on Windows systems. The default behavior can be overridden by setting a system environment variable named BC_DATADIR. On UNIX, the best way to do this is by adding an entry to /etc/profile (or /etc/profile.local to prevent system updates from overwriting your changes). On Windows, the environment variable can be set from the GUI or by using the SETX command on the command prompt. **This directory must exist and be writable by any users who will use BlackChirp before running the program.** Note that if you change the BC_DATADIR environment variable on a Linux system, the program will generate a new config file, so all stored settings (e.g. communication information, last used settings, etc) will be lost. These can be recovered by copying over some or all of the BlackChirp.conf file located in OLD_BC_DATADIR/CrabtreeLab. On Mac OSX and Windows, the information will be preserved, but you may wish to reset the exptNum variable in the settings to restart experiment numbering from 1.

**Use caution if you intend to reset the experiment numbering in the program settings. BlackChirp will overwrite any previously acquired experiment with the same number without warning if the BC_DATADIR value has not been changed.**

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

# Configuring BlackChirp on First Run

After successfully compiling BlackChirp and launching the program, you will need to configure your instrument settings.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

## RF Configuration

Select the Hardware>Rf Configuration menu from the main menu bar to open the following dialog:

![RF Configuration Dialog](images/rfconfig.png)

The dialog is divided into two parts: the TX side which configures the chirp upconversion chain, and the RCVR side which handles the FID downconversion. BlackChirp is designed to allow arbitrary stages of multiplication to the AWG output and the output of a (possibly tunable) local oscillator. The two multiplied signals are then considered to be mixed, and the selected sideband may be further multiplied by an arbitrary factor. On the RCVR side, the FID is mixed with a second oscillator (possibly also controllable and multiplied), and the appropriate sideband is considered to be sent to the oscilloscope.
* **AWG multiplication:** The factor by which the raw frequency output of the Arbitrary Waveform Generator is multiplied prior to mixing with the TX oscillator.
* **TX LO multiplication:** The factor by which the raw frequency output of the TX oscillator is multiplied prior to mixing with the Arbitrary Waveform Generator.
* **TX sideband:** Which sideband from the TX mixer output is selected for further use.
* **TX Total multiplication:** The final factor by which the output of the TX mixer is multiplied.
* **TX Oscillator freq:** The output frequency of the TX oscillator. Pressing the "Apply" button will send this frequency to the actual oscillator if a programmable oscillator like the Valon 5009 is in use.
* **RCVR LO multiplication:** The factor by which the raw frequency output of the RCVR oscillator is multiplied prior to mixing with the FID.
* **RCVR sideband:** Which sideband from the RCVR mixer is sent to the oscilloscope for detection.
* **RCVR LO freq:** The desired downconversion frequency. If a programmable oscillator like the Valon 5009 is in use, the value entered in this box will be divided by the RCVR LO multiplication factor and sent to the device when the "Apply" button is pressed.
* The values displayed in the box at the bottom take into account the minimum and maximum frequencies of the currently configured AWG and the bandwidth of the FTMW oscilloscope.
* The TX settings are only especially useful when using BlackChirp to produce frequency chirps and to send them to the AWG on demand. If a virtual AWG is used, then the settings made here have no practical effect; they will however be recorded in the appropriate data files generated by the program.
* The RCVR settings allow BlackChirp to establish a "real" frequency axis for Fourier transforms by using the downconversion frequency and sideband. If you do not wish to take advantage of this feature, then simply enter 0.0 MHz for the RCVR LO frequency and "Upper" for the RCVR sideband.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)

## Communication settings

All devices that communicate over standardized protocols (TCP socket, RS232, or GPIB) can be configured in the Hardware>Communication menu:

![Communication Dialog](images/communication.png)

Select the device you wish to configure from the appropriate dropdown menu (the menu will be automatically populated with any attached devices), enter its settings, and press the "Test Connection" button. Any problems that occur during the communication test will be reported.

Other devices that communicate over different protocols can be tested using Hardware>Test all connections, which will perform a communication test on all connected pieces of equipment. In the future, more custom dialogs can be added for further configuration (similar to that for the IO board). However, developers may always add appropriate key/value pairs to the BlackChirp settings; these can be accessed using the QSettings object with the appropriate scope. On Linux, settings are stored in a text file located at BC_DATADIR/CrabtreeLab/BlackChirp.conf; on Mac OSX, they are stored using the CFPreferences API, and on Windows, settings are stored in the system registry. See the QSettings documentation for more details.

Once BlackChirp has established communication successfully with all devices, the remainder of the program will be enabled for use.

[top](https://github.com/kncrabtree/blackchirp/wiki/Installation-and-Configuration#contents)