# Git Repo

This repository uses git submodules to source the [CIMulator](https://github.com/adervay1/CIMulator) RTL design.

After cloning this repo, run the following commands in git bash:
```
cd BCIM
git submodule init
git submodule update
```

# Simulation

Note: This RTL simulation was performed on ModelSim - Intel FPGA Starter Edition 2020.1; your results may vary.

The provided .tcl script [sim.do](https://github.com/adervay1/BCIM/blob/main/TB/BCIM_tb/sim.do) uses the ModelSim scripting command reference to encapsulate the base file compilation, work directory mapping and launch simulation. For other simulation tools, the compilation commands will need to be ported to the appropriate syntax or replicated with the nearest equivalent functions.

## Launching Simulation
In ModelSim:
* Navigate to the checkout directory testbench
`cd /BCIM/TB/BCIM_tb/`
* Source the compilation script
`do sim.do`