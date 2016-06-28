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

[top](#contents)

## Chirp file (.chp)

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
