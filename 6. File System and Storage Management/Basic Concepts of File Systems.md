# Basic Concepts of File Systems

## File (Management) System Overview

A method and data structure used by an OS to identify files on a storage device or partition. 
A method of organizing files on a storage device. 
A software structure that manages and stores file data.

## File System Types and Application Scenarios

**All file systems** 1. “Plan the rooms” 2. “Distribute the goods” 3."Record information"
**However** 1. “How the rooms are planned” “How big are the rooms” 2. “How goods are distributed” 3. “How information is recorded” is different.

| Common File Systems | Application Scenario |
| - | - |
| FAT | Used by windows 9X OSs (both FAT16 and FAT32). FAT limits filenames to the 8.3 naming convention (no more than 8 chars before period and no more than 3 after. not case-sensitive, files must begin with a letter or number, can't contain spaces) |
| VFAT | Extension over FAT (introduced in windows 95) . FAT 32 is a extension of VFAT... |
| NTFS | Unique file system structure used by Windows NT  |
| NFS | Network File System is used file file sharing between UNIX systems over the network |
| RAW | A RAW file system indicates that the drive is not preocessed or formated. You cannot directly read or write a drive of the RAW file system (needs pre-processing) |
| ext | Standard file system on GNU/Linux. Features excellent file access performance. More effective against small and medium-sized files. (ext variants incllude ext2, ext3, and ext4)  |
| XFS | A high-performance log file system developed for the IRIX OS (later ported to the Linux Kernel). Excels in large-file processing. Provide smooth data transfer. |
| ISO 9600 | The standard file system for optical disc media.  |

## File Systems on Open Euler

Kernel support for more than 10 types (Btrfs, JFS, ReiserFS, ext, ext2, ext3, ext4, ISO 9960, XFS, Minix, MSDOS, UMSDOS, VFAT, NTFS, HPFS, NFS, SMB, SysV and PROC)
Default file system on Open Euler is ext4

## Swap Space

The swap space on Linux is a partition or a file of the drive. 
When the physical memory is insufficient, the resources that are not frequently accessed in the memory are saved to the preset swap space (if i remember correctly this is during page allocation) so that the memory occupied by the resources is released. In this way, the system has more memory to serve each process. When the content stored in swap space is needed, the system loads the data in the swap space to the memory.

The sum of the physical memory and swap space size is the total virtual memory provided by the system (I guess this is way of looking at it).

## Why is swap space required?

More system memory
Overall system performance improvement (RAM is freed)
Enabling Linux Hibernation (In many linux distros when the system hibernates, data is saved to the swap space, which is then loaded to memory upon next startup)