AWS EBS Volume, Filesystem and Mounting – Interview Notes
Let's understand these three concepts in simple words, with a real-world example and practical commands.
1. What is an EBS volume?
Interview definition:

An EBS (Elastic Block Store) volume is a block-level storage device provided by AWS that can be attached to an EC2 instance to store data.

In simple words: EBS is additional storage that we attach to an EC2 instance.

Example:
- EC2 instance = Computer.
- EBS volume = Additional hard disk connected to that computer.
2. What is a filesystem?
Interview definition:

A filesystem is a method used by an operating system to organize and manage data on a storage device in the form of files and directories.

In simple words: A filesystem organizes storage so Linux can store and manage files and folders.
Why do we create a filesystem?
Imagine you bought a new cupboard.
- EBS disk = Empty cupboard.
- Filesystem = Organization system for arranging things.
- Mount point = Location through which you access the cupboard.
Without a filesystem, Linux cannot normally organize files and directories on a blank disk.

Common Linux filesystems:
- XFS
- ext4
Example command:
sudo mkfs.xfs /dev/nvme1n1


Purpose: Creates an XFS filesystem on the specified blank disk.

Caution
 This command can destroy existing data. Use it only after confirming that the disk is blank and is the correct device.





5. Practical commands – Complete sequence

Here is the order we follow when adding a new EBS volume to EC2.

Step	Command	                                  Purpose
1	lsblk	                              Identify attached disks
2	sudo file -s /dev/nvme1n1	      Check whether a filesystem exists
3	sudo mkfs.xfs /dev/nvme1n1	      Create XFS filesystem if disk is blank
4	sudo mkdir /backup	             Create mount-point directory
5	sudo mount /dev/nvme1n1 /backup   	Mount the filesystem
6	df -hT	                             Check mounted filesystems
7	findmnt /backup	                    Verify the specific mount


3. How to identify filesystem existence
Command                  	Output                           	    Meaning
sudo file -s /dev/nvme3n1	data	                      No recognized filesystem detected
sudo file -s /dev/nvme3n1	SGI XFS filesystem data	       XFS filesystem detected
sudo blkid /dev/nvme3n1 	TYPE="xfs"                     XFS filesystem identified





Step 2: Access the mounted disk
cd /backup
pwd
ls -la


- cd /backup – enters the mount point.
- pwd – confirms your current directory.
- ls -la – lists files, including hidden files.
You can now create a test file:
sudo touch /backup/test.txt


Check it:
ls -l /backup



Very good question. This is the important concept to understand: Why do we need growpart if AWS has already increased the disk from 8 GB to 10 GB?

Let's understand with a real-world example.
1. Imagine a house with a parking area
Suppose you own a house with a parking area.

Initially:
- Total land available = 8,000 sq. ft.
- Parking area = 8,000 sq. ft.
Now you purchase an additional 2,000 sq. ft. of land.

Your total land becomes 10,000 sq. ft.

But your existing parking area is still designed to occupy only 8,000 sq. ft.

You need to expand the parking area to use the additional land.







Step-by-step: 8 GB to 10 GB
1. Initially: EBS volume is 8 GB
EBS disk
8 GB

Partition 1 — 8 GB

XFS filesystem inside this partition


2. Increase EBS volume by 2 GB in AWS

Now the disk becomes 10 GB, but the partition is still 8 GB.
EBS disk
10 GB

Partition 1 — 8 GB

Unused space — 2 GB


3. Run growpart
sudo growpart /dev/nvme0n1 1


This expands partition 1 from 8 GB to 10 GB.

4. Expand the XFS filesystem
sudo xfs_growfs -d /


This allows the XFS filesystem to use the expanded partition capacity.

5. Verify
df -hT


You should see approximately 10 GB for /.

