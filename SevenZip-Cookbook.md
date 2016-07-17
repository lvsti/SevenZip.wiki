### Table of Contents

- [Reading archive contents](#reading)
- [Extracting a file to memory](#extracting-to-memory)
- [Extracting a file to disk](#extracting-to-disk)
- [Creating a new archive](#creating)
- [Adding a file to an existing archive](#adding)
- [Removing a file from an archive](#removing)

### <a name="reading"></a>Reading archive contents

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "foobar.7z"), createIfMissing: false)!
for entry in archive.entries {
    NSLog("%@", entry.name);
}
```

#### ObjC
```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
for (SVZArchiveEntry* entry in archive.entries) {
    NSLog(@"%@", entry.name);
}
```

### <a name="extracting-to-memory"></a>Extracting a file to memory

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "foobar.7z"), createIfMissing: false)!
let entry = archive.entries.first!
let data = try! entry.extractedData();
```

#### ObjC
```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
SVZArchiveEntry* entry = archive.entries.firstObject;
NSData* data = [entry extractedDataWithPassword:nil error:NULL];
```

### <a name="extracting-to-disk"></a>Extracting a file to disk

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "foobar.7z"), createIfMissing: false)!
let entry = archive.entries.first!
try! entry.extractToDirectoryAtURL(NSURL(fileURLWithPath: "stuff.txt"))
```

#### ObjC
```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
SVZArchiveEntry* entry = archive.entries.firstObject;
[entry extractToDirectoryAtURL:[NSURL fileURLWithPath:@"stuff.txt"]
                         error:NULL];
```

### <a name="creating"></a>Creating a new archive

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "new.7z"), createIfMissing: true)!
let dirEntry = SVZArchiveEntry(directoryName: "somedir")!
let fileEntry = SVZArchiveEntry(fileName: "somedir/somefile.txt", 
                                contentsOfURL: NSURL(fileURLWithPath: "/path/to/somefile.txt"))!
try! archive.updateEntries([dirEntry, fileEntry])
```

#### ObjC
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

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "foobar.7z"), createIfMissing: false)!
var entries = archive.entries
let newEntry = SVZArchiveEntry(fileName: "somedir/somefile.txt",
                               contentsOfURL: NSURL(fileURLWithPath: "/path/to/somefile.txt"))!
entries.append(newEntry)
try! archive.updateEntries(entries)
```

#### ObjC
```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
NSMutableArray* entries = [archive.entries mutableCopy];
SVZArchiveEntry* newEntry = [SVZArchiveEntry archiveEntryWithFileName:@"somedir/somefile.txt"
                                                        contentsOfURL:[NSURL fileURLWithPath:@"/path/to/somefile.txt"]];
[entries addObject:newEntry];
[archive updateEntries:entries error:NULL];
```

### <a name="removing"></a>Removing a file from an archive

#### Swift
```swift
let archive = SVZArchive(URL: NSURL(fileURLWithPath: "foobar.7z"), createIfMissing: false)!
var entries = archive.entries
entries.removeFirst()
try! archive.updateEntries(entries)
```

#### ObjC
```objc
SVZArchive* archive = [SVZArchive archiveWithURL:[NSURL fileURLWithPath:@"foobar.7z"]
                                 createIfMissing:NO
                                           error:NULL];
NSMutableArray* entries = [archive.entries mutableCopy];
[entries removeObjectAtIndex:0];
[archive updateEntries:entries error:NULL];
```
