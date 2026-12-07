|               |                                                                            |
| :-----------: | :------------------------------------------------------------------------: |
|  Disk image   |     A file representing the contents of a storage device or partition      |
|    Sector     |           A basic addressable unit of a disk; commonly 512 bytes           |
|   Partition   |                         A defined region of a disk                         |
|  Filesystem   |              The structure used to organise files and storage              |
|     Inode     |          A metadata record describing a file in Linux filesystems          |
|   Metadata    |         Information about a file, rather than its actual contents          |
|  Data block   |                   A unit of storage containing file data                   |
|   Allocated   |                     Storage currently marked as in use                     |
|  Unallocated  |                   Storage currently marked as available                    |
| Deleted entry | A record indicating a file was deleted; its content may or may not survive |
|  Slack space  |       Unused space within the last allocated storage unit of a file        |

- deleting a file doesn't necessarily immediately erase its contents. Its metadata or data might remain recoverable until overwritten or otherwise discarded. Recovery is never guaranteed
