
How I got windows working
Download visual studio,
make sure to check box for ClangC2
Download make for windows
Install ib to C:/ib
Install python to C:/python27

Add the following paths in environment variables. Here is what I used. Paths may vary depending on version

C:\ib
C:\Python27
C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.15.26726\bin\Hostx64\x64
C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\ClangC2\14.10.25903\bin\HostX64
C:\Program Files (x86)\GnuWin32\bin

And don't forget to add .py extension to PATHEXT environment variable

I created a new environment variable under user environment variables called PATHEXT = .py

To use ib, you may use Native Tools Command Prompt for VS 2017. This will start vcvars64.bat which sets up environment for compiling. You may choose to run this yourself if you wish.
