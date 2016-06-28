# Contents

* [Overview](#overview)
* [File Types](#file-types)
    * [Chirp file (.chp)](#chirp-file-chp)
    * [FID file (.fid)](#fid-file-fid)
    * [Header file (.hdr)](#header-file-hdr)
    * [LIF file (.lif)](#lif-file-lif)
    * [Log file (.log)](#log-file-log)
    * [Snapshot file (.snp; -snap.fid~)](#snapshot-file-snp--snap-fid)
    * [Time data file (.tdt)](#time-data-file-tdt)

# Overview

BlackChirp stores acquisition data in numbered "Experiments." Each experiment performed with the program is automatically assigned a number, which the program recalls between sessions and increments with each successive acquisition. Each experiment is saved in a folder according to its number, and the folder contains several different files which store different portions of the experimental data.

Experiment data can be located in the BC_DATADIR directory (for more information on changing this value, see [the configuration instructions](Installation-and-Configuration#program-data-storage)). By default, this is `/home/data` on Linux and Mac systems, and `C:/data` on Windows systems. Experiment z can be found in:

`BC_DATADIR/blackchirp/experiments/x/y/z/`

where `x = floor(z/1000000)` and `y = floor(z/1000)`. In other words, x is the millions digit(s) of the experiment number, and y is the thousands digit(s). This scheme is used to prevent directories from being filled with large numbers of files, which degrades file system performance. Thus, each directory will contain no more than 1000 files or subdirectories. For instance, data files for experiment 12893 would be located at:

`BC_DATADIR/blackchirp/experiments/0/12/12893/`

[top](#contents)

# File Types

Each experiment folder contains several different types of files, each of which records different information about an aspect of the experiment. While this may be slightly inconvenient from the point of view of the end user, breaking the experiment up in this manner allows for more economical data storage and more robust backward compatibility as features of the program involve. For convenience, a set of [python scripts](Python-Analysis-Scripts) have been developed that are capable of reading in all of the data into an easy-to-use python object.

Brief descriptions of the data contained in each file type are given below.

[top](#contents)

## Chirp file (.chp)

The chirp file contains information about the upconversion chain and microwave chirp used with a CP-FTMW measurement. Note that if an experiment did not involve CP-FTMW spectroscopy, this file will not be present. An example of the contents of a chirp file is shown below:

    ChirpConfigAwgMult      1.0     
    ChirpConfigChirpInterval        20.000  μs
    ChirpConfigMixerSideband        -1.0    
    ChirpConfigNumChirps    1       
    ChirpConfigPostChirpProtection  0.300   μs
    ChirpConfigPreChirpDelay        0.100   μs
    ChirpConfigPreChirpProtection   0.010   μs
    ChirpConfigTotalMult    4.0     
    ChirpConfigTxFreq  5760.000        MHz
    ChirpConfigTxMult  2.0     
    
    Segment 4895.000        1520.000        0.5000
    
    #Segment        26500.000       40000.000       0.5000

The file contains several key-value-unit sets delimited by tab characters; these refer to upconversion chain settings needed to convert desired chirp frequencies to raw AWG frequencies and vice-versa, as well as settings pertaining to the chirp's protection/enable pulses, number of chirps, and chirp interval. Following an empty line, a line starting with "Segment" contains the AWG starting frequency and ending frequency (both in MHz) and the duration of the segment in microseconds. If multiple segments were defined, then multiple such lines will appear. After another blank line, a corresponding "#Segment" line appears with the converted chirp frequencies (in MHz) and duration in microseconds.

This file can be loaded in the chirp configuration stage of the Experiment Creation wizard to ensure that a future acquisition uses the same parameters as a previous experiment. However, if the Rf configuration has been changed, then the chirp file will not be able to be loaded successfully, and the program will report an error.

[top](#contents)

## FID file (.fid)

[top](#contents)

## Header file (.hdr)

[top](#contents)

## LIF file (.lif)

[top](#contents)

## Log file (.log)

[top](#contents)

## Snapshot file (.snp; -snap.fid~)

[top](#contents)

## Time data file (.tdt)

[top](#contents)
