### Installation

Basically, users only need to unzip the package, then the SDK is ready for use.

### Licensing

For end-user license agreement, see:

http://www.rendease.com/licensing

Once you are granted a license of Elara core. Please create a text file (which must use .txt as file extension), and copy the license code into it. Then This text file is your license file.

Elara uses network floating licensing. You need to have a machine running license server program in your LAN, other machines in the LAN can dynamically borrow licenses owned by this machine. Each license can allow a few number of machines to run Elara. If you have multiple licenses, you can use them at the same time.

You can also use your local machine to run the license server program, to provide licensing service for your local rendering.

To use the license, please copy the license file to a folder, assuming the folder is `D:/my_licenses`. Then add a line in `manager.ini` which should be in the same folder of `er` executable (if this file does not exist, create it):

```
license_searchpath D:/my_licenses
```

This line specifies the search path for the license server program to look up license files. All license files which you wish to use should be put in this folder.

Now we can use the command line below to run the license server program:

```
er -licsvr
```

If you only use your local machine for rendering, now you can render without limitations as long as you keep the license server running.

If the license server program is running on another machine in your LAN, please add the line below to `manager.ini`：

```
license_server X.X.X.X
```

`X.X.X.X` should be the IP address of the machine running license server.
