# File System of OpenEuler and Related Operations

---

## Part 1

---

## Drive Types

Storage media: HDD, SSD
Interface Types: IDE, SCSI, SATA, SAS, FC
> These do not refer only to physical but also abstract interfaces

## Drive Interface Description

Two command sets are commongly used in drive data transfer ATA and STACI. These logical interfaces (that can be seen as protocols). Generally, data can be transfered either in parallel or in series.
Transfered in parallel = IDE (PATA).
If in series = SATA
In SCSI, data can be transfered in parallel and in series (Interface is called SCSI when data is transfered in parallel. Interface is called SAS when in serial.)
FC is a special interface.
Parallel interfaces are rare nowadays. Most types of drives are SATA or SAS.
NL-SAS combines SATA and SAS (SATA capacity + SAS interface)

| Drive Interface | Description |
| - | - |
| Integrated Drive Electronics (IDE) | The earliest  general standard for HDDs. All electronic integrated drivers, including SCI, adopt the IDE standard. |
| Serial ATA (SATA) | Distinct from IDE, which is also known as Parallel ATA (PATA). The IDE interface is often call parallel port and the SATA interface is called the serial port |
| Small Computer System Interface (SCSI) | Drivers adopting the SCSI interface are SCSI drives. Serial Attached SCSI (SAS) is a serial implementation of the SCSI interface. SCSI drives are usually used on servers. Compared with PATA and SATA drives, SCSI drives provide higher performance, stronger stability and support hot swap. However, SCSI drive have disadvantages such as small capacity, loud noise, and high cost. |
| Fiber Channel (FC) | FC Interfaces enable drives to connect directly using optical fiber, improving the I/O performance of high-throughput performance in intensive systems |

## Viewing Drive Information on Linux (1)

fdisk -l: view information about all drives in the system, including mounted and unmounted
df -h: used to check the mounting status, spaces, and usage of drives

## Drive Partitioning

Through drive partitioning, a drive is divided into multiple logical storage units called partitions. The admins can use different partitions for different functions.

### Advantages

- The available space of application or users can be restricted
- The machine can boot into multiple OSs from different partitions on the same drive
- OS files are separated from program users and files
- A separate area can be created for OS virtual memory swapping
- Drive space usage can be restricted to improve the performance of diagnosis to image backups

## Drive Partition Types  

When you partition a drive you modify the drive partition table.

### MBR partitioning scheme

**Primary partition**: Cannot be partitioned into other types of partitions. Therefore, each primary partition is equivalent to a logical drive.
**Extended partition**: Extended partitions and logical partitions are designed to break the limitation that only 4 partitions can be stored in the partition table. An extended partition cannot be directly used, you must partition it as one or more logical partitions.

- **Logical partition**: Multiple logical partitions can be created in the extended partition

The size of a sector is 512 bytes (due to historical reasons, drives used to be way smaller).
First sector stores two things:

1. The **Master Boot Record (MBR)**: With a size of 446 bytes, the MBR contains the boot loader.
2. **Partition Table Record**: Records partition information. When you partition a drive you are actually modifying the partition table of the drive. The MBR partition table can only record information about 4 partitions due to size limit (3 primary partitions and 1 extended partition).

The extended partition records the location of the logical partition table (it simply records a location)

## Drive Partition Naming

There are no drive letters in Linux. You access a device through the device name. Device names are stored in /dev

### Device are named as follows

#### **/dev/xxyN**

- **xx** indicates the device type, which can be hd (IDE drive), sd (SCSI drive), fd (floppy disk drive), or vd (virtio drive, though it can be represented by sd or hd)
- **y** indicates the device where the partition is located. /dev/hda, for example, indicates the first IDE drive, while /dev/sdb indicates the second SCSI drive.
- **N** indicates the partition number. The primary partitions are numbered from 1 to 4. The logical partitions start from 5 (even if there is no primary partition 2, 3 or 4).

**!** On linux, SAS, SATA, and SSD drives are identified by sd, and IDE drives are identified by hd.

---

## Part 2

---