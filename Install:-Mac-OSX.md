To install RoboPuzzle on Mac OSX please follow the following steps:

1. Install Julia 1.2 [[LINK]](https://julialang-s3.julialang.org/bin/mac/x64/1.2/julia-1.2.0-mac64.dmg)

2. Launch Julia (hint: use Cmd-Space then type **julia** and hit [ENTER])

3. Run the following commands (copy and paste each line, then press [ENTER] to run, to paste you might have to right click within the window and select "Paste")
```julia
using Pkg
Pkg.add(PackageSpec(url="https://github.com/scottiealexander/RoboPuzzle.jl.git"))
```

4. That command should take a little while to complete. Once it is done, run the following command:
```julia
import RoboPuzzle
```

5. That command might take a pretty long time, but once it'd done the installation should be complete!