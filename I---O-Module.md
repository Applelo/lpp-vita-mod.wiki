##I/O Environment Variables
`SET` - Seek SET value in u32 format for I/O functions.

`CUR` - Seek CUR (Current) value in u32 format for I/O functions.

`END` - Seek END value in u32 format for I/O functions.

`FREAD` - Attribute for I/O functions for opening a file with Read attribute.

`FWRITE` - Attribute for I/O functions for opening a file with Write attribute.

`FCREATE` - Attribute for I/O functions for opening a file with Create/Write attributes.

`FRDWR` - Attribute for I/O functions for opening a file with Read/Write attributes.

##I/O Functions

**s64 io.open(string file,int attribute)** - Open a file.

Sample usage: `fileStream = io.open("cache0:/file.txt",FCREATE)`

***

**string io.read(s64 filestream,u64 size)** - Read from an opened file.

Sample usage: `text = io.read(fileStream,10)`

***

**void io.write(s64 filestream,string text,u64 size)** - Write a text in an opened file.

Sample usage: `io.write(fileStream,"Text written with LPP", 21)`

***

**u64 io.size(s64 filestream)** - Get size of an opened file.

Sample usage: `size = io.size(fileStream)`

***

**u64 io.seek(s64 filestream,u32 pos,u8 type)** - Move pointer in an opened file.

Sample usage: `size = io.seek(fileStream, 0, END) -- Move to the end of the file`

***

**void io.close(s64 filestream, [bool extdata_file])** - Close an opened file.

Sample usage: `io.close(fileStream)`