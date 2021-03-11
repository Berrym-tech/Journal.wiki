Max Berry
System Fundamentals
2/25/2021

Journal

**Indexed Allocation-** When you use Linked allocation, it will solve the external fragmentation and file growth problems of contiguous allocation. It will also introduce another issue, one that comes with some problems of its own. That issue is that it will introduce no direct access and scattered block pointers. When you use Indexed allocation, it will address all the problems that come with both Linked allocation and it will fix external fragmentation.
**Contiguous Allocation-** The method that a basic file system uses to place logical file blocks onto the physical medium.

**Linked-List Allocation-** An advantage of having the linked-list allocation approach is that files can grow dynamically with incremental allocation of blocks. One issue that arises with Linked-List Allocation is that sequential accesses may suffer since blocks could not be contiguous.

**Segment-Based Allocation-** Provides the flexibility to break the allocation into a number of contiguous disk regions and it will permit contiguous allocation to reduce disk seek time.

**Indexed Allocation- ** Will use an index table to track block locations. This system provides a fast way for disk location to lookup random accesses.
Multilevel Indexed Allocation- Small files can be accessed through the first 12 pointers, while large files can grow with incremental allocations of index blocks.

**Inverted Allocation-** This allocates a disk block by hashing the file block content to a disk block location.

**Disc Structure-** They provide the bulk of disk storage, and each platter is divided into several tracks and those tracks have several sectors. A cylinder is a set of tracks that are all positioned at the same place on all the tracks.

**Seek time -** Time taken to move the read/write head to required track/cylinder (includes start-up and settle-down times). Average seek times are 5-10ms. 

**Latency time -** The time taken for the disk to spin around so that the required sector is under the head. 

**Transfer time -** The time it takes to perform the data transfer between disk and main memory.

**Contiguous Allocation-** Each file is allocated contiguous disk blocks. For each file, the device directory contains the location of its starting block and the number of blocks. 

**Chained (Linked) Allocation-** This is achieved by allowing the disk space to be allocated randomly. A file’s space is linked to a list of blocks. The computer uses pointers are maintained to the first and last blocks. Each of the blocks will point to its successor.

_**Questions**_
I have used cloud storage in the past. I actually prefer to use cloud storage because it is more easily accessible when you are not at your main computer.
I believe that Continuous Allocation is the best method for allocating hard drive space.
