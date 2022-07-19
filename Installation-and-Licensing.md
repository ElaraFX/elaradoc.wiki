## Installation

Basically, users only need to unzip the package, then the SDK is ready for use.

## Licensing

#### Purchasing license

Unlicensed copy of Elara will generate images with watermarks. Please email to marketing@elarafx.com for price details and purchase requests.

To grant you a license, we need to know the unique ID of your machine. To view it, you need to download and install Elara, then find `er` executable in your installation folder, and type in this command:

```
er -id
```

The output looks like:

```
INFO> Unique ID of your machine:

3C0C263D-6F5423C8-2FE8FD04-E7EF5AC7-DCB8003B
```

After verification and approval of your request, we will send you the unique license bound to your machine via e-mail.

#### Deploying license
For end-user license agreement, see:

http://www.elarafx.com/licensing

Once you are granted a license of Elara core, please create a text file (which must use .txt as file extension), and copy the license code into it. Then This text file is your license file.

Elara uses **network floating licensing** model. You need to have a machine running license server program in your LAN, other machines in the LAN can dynamically borrow licenses owned by this machine. Each license can allow a few number of machines to run Elara. If you have multiple licenses, you can use them at the same time.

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

## Third-party Libraries

Elara uses the following open-source third-party libraries to support various important features. We **appreciate** all contributors of these great libraries very much.

  - Boost 1.60.1
  - zlib 1.2.8
  - libjpeg 7.0
  - libpng 1.6.22
  - libtiff 4.0.6
  - OpenEXR 2.2.0
  - OpenImageIO 1.6.11
  - OpenSubdiv 3.0.4
  - GLFW 3.2.0
  - LLVM 3.4.2
  - OpenShadingLanguage 1.7.2
  - TBB 4.3
  - HDF5 1.10.0
  - OpenVDB 3.2.0
  - OpenSSL 1.0.2
  - Alembic 1.7.0
