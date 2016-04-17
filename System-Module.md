**void System.exit(int exitmode or void)** - Exit homebrew and returns to Main Menu (void or 0) or to go back LiveArea (1)

Sample usage: `System.exit()`

***

**void System.deleteFile(string path)** - Delete a file.

Sample usage: `System.deleteFile("cache0:/file.txt")`

***

**void System.deleteDirectory(string path)** - Delete a directory.

Sample usage: `System.deleteDirectory("cache0:/dir")`

***

**void System.rename(string path,string path2)** - Move or rename a file/directory.

Sample usage: `System.rename("cache0:/file.txt","cache0:/file.sh")`

***

**void System.createDirectory(string path)** - Create a directory.

Sample usage: `System.createDirectory("cache0:/test_dir")`

***

**table System.listDirectory(string path)** - List a directory.

Sample usage: `list_dir = System.listDirectory("cache0:/test_dir/")`

***

**bool System.doesFileExist(string path)** - Check if a file exists.

Sample usage: `System.doesFileExist("cache0:/test.txt")`

***

**void System.wait(int microseconds)** - Wait for an amount of microseconds.

Sample usage: `System.wait(800000)`

***

**bool System.isBatteryCharging()** - Check if battery is currently under charge.

Sample usage: `if System.isBatteryCharging() then ... end`

***

**int System.getBatteryPercentage()** - Returns battery lifetime percentage.

Sample usage: `percentage = System.getBatteryPercentage()`

***

**int System.getBatteryLifetime()** - Returns battery lifetime in seconds.

Sample usage: `lifetime = System.getBatteryLifetime()`

***


**void System.powerTick()** - Prevents PSVITA to go in standby mode.

Sample usage: `System.powerTick()`

***

**void System.loadElf(string filename)** - Load a VELF PSVITA homebrew.

Sample usage: `System.loadElf("cache0:/ftpVita.velf")`

***

**string System.getLanguage(void)** - Returns language.

Sample usage: `lang = System.getLanguage()`

***

**string string System.getSize(void)** - Returns size max and size min.

Sample usage: `max, min = System.getSize()`

***

**string System.getMacAddress(void)** - Returns mac address.

Sample usage: `mac = System.getMacAddress()`

***

**string System.getIpAddress(void)** - Returns ip address.

Sample usage: `ip = System.getIpAddress()`

***

**table System.getTime(void)** - Return a table with the current time. The table contains the following elements : hour, minutes, seconds, microseconds, year, month, day.

Sample usage: `time = System.getTime()`