# Prerequisites

* C++11 compliant compiler (e.g., gcc 4.8+)
* Qt 5.3 or newer core, gui, network, and serialport modules and development files.
* Qwt 6.1 or newer (http://qwt.sourceforge.net/) compiled against Qt 5. Note that the Qwt binaries distributed with some Linux distributions, including openSUSE Leap 42.1, are compiled against Qt 4. Use of these binaries will cause the program to crash immediately on launch. The Qwt header files should be accessible under <qwt6/****.h>. A symlink named qwt6 in /usr/include that points to the directory containing the Qwt header files is sufficient.
* GNU Scientific Library 1.16 or newer together with a supported BLAS library. See the GSL documentation for a discussion of BLAS library options.

# Initial configuration

* Copy the file config.pri.template to config.pri. This file, which is ignored by git, can be used to configure your hardware selections, which program features are enabled, and any other compilation-related features that you require for your system. The config.pri file is processed by qmake; see the qmake documentation (http://doc.qt.io/qt-5/qmake-manual.html) for a full description additional options.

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

* **Anytime the config.pri file is edited, the entire program must be rebuilt for changes to take effect.** If you use the Qt Creator IDE, this can be accomplished by selecting "Rebuild project." Otherwise, a "make clean" followed by "make" should suffice.

## Program Data Storage

* BlackChirp stores all of its data (with the exception of user-specific display settings) under a single directory. By default, BlackChirp is configured to use the directory /home/data on UNIX systems and C:\data on Windows systems. The default behavior can be overridden by setting a system environment variable named BC_DATADIR. On UNIX, the best way to do this is by adding an entry to /etc/profile (or /etc/profile.local to prevent system updates from overwriting your changes). On Windows, the environment variable can be set from the GUI or by using the SETX command on the command prompt. **This directory must exist and be writable by any users who will use BlackChirp before running the program.** Note that if you change the BC_DATADIR environment variable, the program will generate a new config file, so all stored settings (e.g. communication information, last used settings, etc) will be lost. These can be recovered by copying over some or all of the BlackChirp.conf file located in OLD_BC_DATADIR/CrabtreeLab.

# Configuring BlackChirp on First Run

After successfully compiling BlackChirp and launching the program, you will need to configure your instrument settings. First, select the Hardware>Rf Configuration menu:
![RF Configuration Dialog](images/rfconfig.png)