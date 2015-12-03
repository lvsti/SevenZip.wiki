### Table of Contents

- [Reading archive contents](#reading)
- [Extracting a file to memory](#extracting-to-memory)
- [Extracting a file to disk](#extracting-to-disk)
- [Creating a new archive](#creating)
- [Adding a file to an existing archive](#adding)
- [Removing a file from an archive](#removing)

### <a name="reading"></a>Reading archive contents

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
for (SVZArchiveEntry* entry in archive.entries) {
    NSLog(@"%@", entry.name);
}
```

### <a name="extracting-to-memory"></a>Extracting a file to memory

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
SVZArchiveEntry* entry = archive.entries.firstObject;
NSData* data = [entry extractedDataWithPassword:nil error:NULL];
```

### <a name="extracting-to-disk"></a>Extracting a file to disk

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
SVZArchiveEntry* entry = archive.entries.firstObject;
[entry extractToDirectoryAtURL:[NSURL fileURLWithPath:@"stuff.txt"]
                         error:NULL];
```

### <a name="creating"></a>Creating a new archive

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"new.7z"]
                                 createIfMissing:YES
                                           error:NULL];
SVZArchiveEntry* dirEntry = [SVZArchiveEntry archiveEntryWithDirectoryName:@"somedir"];
SVZArchiveEntry* fileEntry = [SVZArchiveEntry archiveEntryWithFileName:@"somedir/somefile.txt"
                                                         contentsOfURL:[NSURL fileURLWithPath:@"/path/to/somefile.txt"]];
[archive updateEntries:@[dirEntry, fileEntry] error:NULL];
```

### <a name="adding"></a>Adding a file to an existing archive

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
NSMutableArray* entries = [archive.entries mutableCopy];
SVZArchiveEntry* fileEntry = [SVZArchiveEntry archiveEntryWithFileName:@"somedir/somefile.txt"
                                                         contentsOfURL:[NSURL fileURLWithPath:@"/path/to/somefile.txt"]];
[entries addObject:newEntry];
[archive updateEntries:entries error:NULL];
```

### <a name="removing"></a>Removing a file from an archive

```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
NSMutableArray* entries = [archive.entries mutableCopy];
[entries removeObjectAtIndex:0];
[archive updateEntries:entries error:NULL];
```
