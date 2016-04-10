Once you installed Elara SDK, the installation folder should contain the following folders:

- bin
- doc
- include
- lib
- shaders

The bin folder contains binary files and configuration files of Elara executables and DSOs:

- er

  This is the command line tool of Elara executable. One can render an ESS file into image files directly using this tool. We will introduce the commands that can be used with this tool when we describe ESS format.

- oslc

  This is the command line executable of OSL compiler. Please refer to OSL specification for its usages.

- oslinfo

  This is the command line tool for querying information of a compiled OSL object (with .oso extension). Please refer to OSL specification for its usages.

- liber

  This is the DSO of Elara core library. The Elara executable is just a simple command line tool which calls this core library. Integrating Elara functionalities into your applications requires linking to this core library.

- liber_shader

  This is the DSO of Elara built-in C++ shader library. We will introduce built-in shaders in this library when we describe writing C++ procedurals or light filters.

The doc folder contains documentation including this manual, as well as source code files for tutorials.

The include folder contains C++ header files of Elara SDK, and C++ header files of the OSL version which Elara links to. All declarations of Elara APIs reside in these files. You need to include these files to access Elara functionalities.

The lib folder contains object file libraries for static linking to Elara libraries:

- liber.lib

  The object file library for static linking to Elara core.

- oslcomp.lib

  The object file library for static linking to OSL compiler. The oslc tool is built based on this library.

- oslexec.lib

  The object file library for static linking to OSL runtime.

- oslquery.lib

  The object file library for static linking to OSL query. The oslinfo tool is built based on this library.

The shader folder contains all built-in OSL shaders released with Elara SDK. We will introduce some important shaders in there when we describe Elara nodes. Other shaders not covered in this manual are provided for reference.

Most of the times, you only need linking to liber when integrating Elara into your applications, or writing C++ procedurals or light filters. However, for different tasks, you need to include different C++ header files. Specifically, when you want to create a scene and render with Elara, you only need to include the all-in-one header `<ei.h>`; however, when you want to write procedurals or light filters, you only need to include `<ei_shaderx.h>`.
