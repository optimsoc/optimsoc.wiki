# Project Description
The goal of this project is to 

1. make OpTiMSoC components available as fusesoc cores
2. simulate and synthesize OpTiMSoC systems with fusesoc

# Dependencies
## fusesoc

* (IN PROGRESS) fusesoc Vivado backend for synthesis: https://github.com/olofk/fusesoc/pull/93
* (IN PROGRESS) core naming concept in fusesoc. Currently in discussion.
* (IN PROGRESS) conditional include of sources depending on build enviornment: https://github.com/olofk/fusesoc/issues/103

## OpTiMSoC


# Code
- OpTiMSoC working branch for this conversion is `fusesoc`
- We have a fusesoc fork at https://github.com/wallento/fusesoc
- Additional cores to support boards are at https://github.com/wallento/fusesoc_cores/


# Project Plan
## Milestone 1: Simulation of `compute_tile` with Verilator (early prototype)

* Not yet integrated with installed optimsoc framework and custom project
* Requires many external dependencies from obscure repositories 

```shell
# get optimsoc
cd ~/src
git clone git@github.com:optimsoc/sources.git optimsoc
cd optimsoc
git checkout fusesoc

# get, build and install fusesoc
cd ~/src
git clone git@github.com:wallento/fusesoc.git
cd fusesoc
./configure --prefix=$HOME/install/fusesoc
make
make install

# get common core files
cd ~/src
git clone git@github.com:wallento/fusesoc_cores.git

# build and run simulation
cd ~/src/optimsoc
~/install/fusesoc/fusesoc --verbose --cores-root $HOME/src/optimsoc --cores-root $HOME/src/fusesoc_cores sim optimsoc:sim:compute_tile
```

Open questions:

* how do we best pass parameters to verilator (e.g. our mem init file)
* can we split the build and run part of the simulation?

## Milestone 2: Synthesis of `compute_tile` with Vivado for nexys 4 DDR (early prototype)

* Fusesoc-built synthesis for a `compute_tile` design targeting a Nexys 4 DDR board
* Backend: Vivado

```shell
# same setup as in Milestone 1
~/install/fusesoc/fusesoc --verbose --cores-root $HOME/src/optimsoc --cores-root $HOME/src/fusesoc_cores build optimsoc:system:compute_tile_dm-nexys4ddr
```