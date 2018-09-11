To install RoboPuzzle on Windows 10 please follow the following steps:

### 1. Install Python and Matplotlib
1. Install Python 3.7 [[LINK]](https://www.python.org/ftp/python/3.7.0/python-3.7.0-amd64.exe)

2. Launch PowerShell (hint: type **powershell** into the Windows/Cortana search bar to find the application launcher)

3. run the following commands (copy-and-paste the first line into PowerShell then press enter, then do the same for the next line):
```bash
cd ~/AppData/Local/Programs/Python/Python37
./python.exe -mpip install matplotlib
```
4. Exit PowerShell

### 2. Install Julia and RoboPuzzle
1. Install Julia 1.0 [[LINK]](https://julialang-s3.julialang.org/bin/winnt/x64/1.0/julia-1.0.0-win64.exe)

2. Launch Julia (hint: type **julia** into the Windows/Cortana search bar to find the application launcher)

3. Run the following commands (copy and paste each line, then press [ENTER] to run, to paste you might have to right click within the window and select "Paste")
```julia
ENV["PYTHON"] = joinpath(homedir(), "AppData", "Local", "Programs", "Python", "Python37", "python.exe")
using Pkg
Pkg.add(PackageSpec(url="https://github.com/scottiealexander/RoboPuzzle.jl.git"))
```

4. That command should take a little while to complete. Once it is done, run the following command:
```julia
import RoboPuzzle
```

5. That command might take a pretty long time, but once it'd done the installation should be complete!