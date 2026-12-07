```md
# information

- exiftool
- base64
- xxd
```

```md
# Glory of the Garden

- exiftool
- strings
- base64
```

```md
# Enchance!

- cat
- string
- read.
```

```md
# Sleuthkit Intro

- .img stored raw information, can store entire disk partition
- mmls
- read the question.
- fsstat -o
- fls -o sector_offset/2048
- fls -r -d -o 2048 disk.img (look for deleted files)
- icat
- !!!!Sleuth Kit
```

```md
# Disk, disk, sleuth!

- fls -o sector_offset
- icat -o sector_offset name
- srch_strings
- grep -o '\{[^}]\*\}'
```

```md
# Disk, disk, sleuth! II

- fls -o sector_offset name.img -metadata_address/inode
- icat -o sector_offset name.img -metadata_address/inode
```
