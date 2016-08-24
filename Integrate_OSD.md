# Switch OpTiMSoC to Open SoC Debug

This page outlines the plans to switch the debug system into Open SoC Debug

## Hardware Components

### Interconnect
- Use new ring implementation instead of lisnoc16
- OSD Implementation: https://github.com/opensocdebug/hardware/tree/firstdraft-impl/interconnect/common
- debug_ring (without _expand)
- glip to DII (de-)packetization by HIM: https://github.com/opensocdebug/hardware/blob/firstdraft-impl/modules/him/common/osd_him.sv

### Debug Modules

#### controller module (SCM in OSD, TCM in OpTiMSoC)
- https://github.com/opensocdebug/hardware/blob/firstdraft-impl/modules/scm/common/osd_scm.sv

#### Memory access (MAM)
- Goal: Access memory connected over wishbone through the Diagnosis Interconnect (DI)
- Old implementation in https://github.com/optimsoc/sources/tree/master/src/soc/hw/debug_system/verilog/ mam_*.v
- Specs in https://github.com/opensocdebug/hardware/blob/firstdraft-impl/modules/mam/doc/specification.md
- New implementation in https://github.com/opensocdebug/hardware/blob/firstdraft-impl/modules/mam/common/osd_mam.sv
- Missing: MAM System Interface <-> Wishbone

#### System Trace Module (STM)
- Use new implementation in OSD: 
  https://github.com/opensocdebug/hardware/tree/firstdraft-impl/modules/stm
- spec draft: https://github.com/opensocdebug/hardware/blob/firstdraft-impl/modules/stm/doc/specification.md
- Implementation currently being worked on, but not yet pushed?

#### instruction trace from core (OpTiMSoC: ITM; OSD: CTM)
- OSD implementation in https://github.com/opensocdebug/hardware/tree/firstdraft-impl/modules/ctm
- not yet implemented for OpenRISC
- Currently not implemented in SystemVerilog

## Software
- (Fully?) replaces liboptimsochost
- First software version available at https://github.com/opensocdebug/software/tree/draft

## Implementation Plan
### [DONE] Milestone 1: Bootstrap
1. Remove all debug support from optimsoc
2. Integrate new ring interconnect and SCM controller module
3. Connect to system with OSD software
4. Document all steps to get system running

Goal: Connection from host to optimsoc system in simulation and enumeration of debug modules (none available) is possible through the new open soc debug software tools.

Notes
- Initially copying the source code into our tree should be sufficient; switch to fusesoc or other code integration if that is ready.

### [PARTLY DONE] Milestone 2: Memory Initialization
1. Create Memory Access Module for OSD based on existing MAM with Wishbone interface (testbench!)
2. Integrate new MAM into 

Goal: Software can run on an OpTiMSoC system again (execution visible in simulation waveforms, or similar)

Testing:
- use integrate-mam branch
- build optimsoc
- run compute_tile_simonly with `--USE_DEBUG 1` 
- connect with `opensocdebugd tcp`
- connect with osd-cli

```shell
# build optimsoc
cd ~/src/optimsoc
git checkout integrate-mam
make

# build software
. ~/src/optimsoc/objdir/dist/optimsoc-environment.sh
cd ~/src
git clone https://github.com/optimsoc/baremetal-apps.git
cd baremetal-apps/hello
make

. ~/src/optimsoc/objdir/dist/optimsoc-environment.sh

mkdir ~/buildout-integrate-mam
cd ~/buildout-integrate-mam
optimsoc-fusesoc --cores-root $HOME/src/optimsoc/examples sim --build-only optimsoc:examples:compute_tile_simonly --USE_DEBUG 1
build/optimsoc_examples_compute_tile_simonly/sim-verilator/obj_dir/Vtb_compute_tile --vcd

# on another console
. ~/src/optimsoc/objdir/dist/optimsoc-environment.sh
opensocdebugd tcp

# on yet another console
osd-cli

# inside osd-cli
reset -halt
mem loadelf /home/no56hud/src/baremetal-apps/hello/hello.elf 2
start

# now the system runs. after a couple of seconds, the simulation should stop and in `~/buildout-integrate-mam/stdout.000` the output of the application should be recorded.
```

For Synthesis:
```shell
optimsoc-fusesoc --cores-root /home/no56hud/src/optimsoc/examples build optimsoc:examples:compute_tile_nexys4ddr
opensocdebugd uart device=/dev/ttyUSB1 speed=115200
osd-cli
mem test
```

TODO: errors during reading memory, not needed for current demo

### [DONE] Milestone 3: Integrate Software Traces

```shell
optimsoc-fusesoc --cores-root /path/to/optimsoc/sources/examples build optimsoc:examples:system_2x2_cccc_nexys4ddr
opensocdebugd uart device=/dev/ttyUSB1 speed=12000000
export PYTHONPATH=$OPTIMSOC/host/lib/python2.7/site-packages/
python $OPTIMSOC/host/share/opensocdebug/examples/runelf.py --no-ctm hello.elf --verify-memload
```

You can then find `stm003.log`, `stm006.log`, `stm009.log` and `stm012.log`