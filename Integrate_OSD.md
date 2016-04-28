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
### Milestone 1: Bootstrap
1. Remove all debug support from optimsoc
2. Integrate new ring interconnect and SCM controller module
3. Connect to system with OSD software
4. Document all steps to get system running

Goal: Connection from host to optimsoc system in simulation and enumeration of debug modules (none available) is possible through the new open soc debug software tools.

Notes
- Initially copying the source code into our tree should be sufficient; switch to fusesoc or other code integration if that is ready.

### Milestone 2: Memory Initialization
1. Create Memory Access Module for OSD based on existing MAM with Wishbone interface (testbench!)
2. Integrate new MAM into 

Goal: Software can run on an OpTiMSoC system again (execution visible in simulation waveforms, or similar)

### Milestone 3: Integrate Software Traces

Goal: printf() and OPTIMSOC_TRACE messages are received by the host.