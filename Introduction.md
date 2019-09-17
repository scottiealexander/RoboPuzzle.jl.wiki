### Install (if you haven't already)

```julia
import Pkg
Pkg.add(Pkg.PackageSpec(url="https://github.com/scottiealexander/RoboPuzzle.jl"))
```

### Import the RoboPuzzle module and start level 1
```julia
import RoboPuzzle
RoboPuzzle.run()
```

### Commands
```julia
left()    # turn the player leftwards
right()   # turn the player rightwards
forward() # move the player forward 1 square in the direction that it is facing
green()   # check if the square the player is currently on is green
red()     # same as above, but for red
blue()    # save as above, but for blue
```