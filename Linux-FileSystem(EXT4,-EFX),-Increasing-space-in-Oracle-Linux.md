# File System in an OS:

So all the data we save are all on the physical hard drive (just on a piece of silicon and billions of microscopic mathematic circuit drawn on them). The operating system need to map every data we keep in an organised way or it wont be able to find the data when required. Like we need to organize our things in a organized way to find them when required. This organising things inside the memory is the job of Filesystem.

Now Linux mainly uses 2 file system.

## Ext4: 

This system is like a standard library system. Imagine a library with 1000s of books, how will anyone organize it. First there will an index. All the books will be organises in shelves, and the location of all books (i, e this book is places on bookshelve number 24, slot number 76, serial number 123 etc), all these details is saved on the index. The entire library structure is planned from the start. Like architects pre draw the entire design

like bookshelf 34 is entirely for history books, this bookshelve 77 for physics books, bookshelve 22 if for literature books and bookshelf 22's slot number 6 is for mystery genre books.

All these things are pre designed so that the librarian will know very quickly where to find this book.

This is basically the ext4 file system about, simple, predictable and a well structured design. This is the standard filesystem for most Linux.

## XFS:- 

This filesystem is what most enterprises grade Linux distributions use like Oracle Linux. With ext4, as everything is pre planned, if suddenly a huge file like 10 TB is put on the memory, the OS wont be able to properly organize it, simply put it somewhat less flexible. So enterprise grade Linux distribution like Oracle Linux uses xfs filesystem.

This is like a highly active and dynamic warehouse. Imagine, in a standard library where everything is pre organized and predictable, a warehouse is highly Dynamic and changeable. There the designer and manager has to be highly adaptable. If suddenly a huge amount of materials come to tbe warehouse, they have allocate more space to it. This is what xfs filesystem does. 

### To understand how it does this lets visualize how it is different from ext4.

Remember we talked about indexes, in ext4 every index is planned from the creation. So it can run out. When the oracle database or any similar heavy weight application runs, it creates many temporary logs of files, and the librarian or the manager has to hand the file a index entry. In ext4 the index can run out and it can't create more as everything is preplanned. So even if many physical memory is left the OS can't create more files stopping the application. But in xfs the index will never run out as everything is highly dynamic. So it can handle heavy weight applications.

2nd point. Parallel processing. There are multiple cpu cores which can handle complex mathematics parallely by itself, the parallel processing. But in case of ext4, every bookshelve exist in the same logical area, so different CPU core or different librarians can sometimes get in each other's way. In xfs the warehouse is divided into many different logical area's each section has different managers or CPU cores, so this increases the speed significantly which helps running heavy weight applications.

Third is trees. Both ext4 and xfs uses trees ot mathematical map to arrange the data in the physical memory. Without that it wont be able to find the tree. This is similar to a dictionary where is every word is sorted. Ext4's tree is like this:

Index number, and a small description of the data in it and the location of the physical circuit there data is at.

For xfs is this:

Index number and the location of the physical circuit there data is at. Thats it.

A combination of all of these factors make xfs file system much more suited enterprises grade Linux distributions.
# Increasing the size in Oracle Linux VM:

## Current status of the storage:

<img width="1033" height="370" alt="image" src="https://github.com/user-attachments/assets/76f998e6-e5ae-4d5e-8782-4599787797f0" />

This thing, the file system is how an OS manages its data. Lets understand filesystem properly. 



### Step 1: First step give more space to the VM.

