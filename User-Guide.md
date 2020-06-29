# Instantiation

To use the class or object you must instantiate it like any other class or object.

``` BASIC
Set Spider = New Uspider
```

# Configuration

After instantiation, you will need to configure the instance you have just created. 
Here is an example:

``` BASIC
Spider.logging = true
Spider.destFolder = "D:\Uspider"
Spider.separateFolders = true
Spider.xcopyParameters = "/d /e /r /y /h"
Spider.isBlackList = false
Spider.customList = ""
Spider.logDir = "D:\"
Spider.logName = "UspiderLog.txt"
```

Explanations:

## Spider.logging

This option toggles logging.    
By default, logs will be saved as "Uspider_log.txt" in the same folder where Uspider.vbs exists.  
It could be configured using `Spider.logDir` and `Spider.logName`.  

`true`: Turns logging on.    
`false`: Turns logging off.    

## Spider.logDir

This defines the directory of the log file (Not including filename).

## Spider.logName

This defines the filename of the log file (Not including file path).

## Spider.destFolder

This option defines the destination folder where all the copied files will be stored.

## Spider.separateFolders

This option decides whether files copied from different devices are categorized into different sub-folders.    
The sub-folders will be named with the device's Volume Serial Number (obtained from "Win32_LogicalDisk" Class).
    
`true`: Use separate folders.    
`false`: Copy all files directly into the destination folder.   

## Spider.xcopyParameters

Uspider uses `xcopy.exe` to copy files from devices.    
This option stores the parameters you would like to use with `xcopy`.    
Execute `xcopy /?` in Command Prompt to see all available options to further customize the copying behavior.   

## Spider.isBlacklist

Uspider allows you to create a custom list to include/exclude certain devices.    
This option defines the type of your Custom List.

`true`: Black List: ONLY files inside the listed devices WILL BE copied.    
`false`: White List: files inside the listed devices will NOT be copied.    

## Spider.customList

This is the custom list mentioned above, which stores the Volume Serial Number.    
Different volume serial number should be separated using ",", or whatever you like (just ensure they are separated!).  

Example:

``` BASIC
Spider.customList = "AAAAAAAA,BBBBBBBB,CCCCCCCC"
```

You can use a simple script I created (getVolumeSN.vbs) to obtain Volume Serial Numbers for all of your devices.    
To learn more about "Win32_LogicalDisk", please check out: [Win32_LogicalDisk class | Microsoft Docs](https://msdn.microsoft.com/en-us/library/aa394173.aspx)

# Run!

Execute init() function to get your instance up and running.

``` BASIC
Spider.Init()
```