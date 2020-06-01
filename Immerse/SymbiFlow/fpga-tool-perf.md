Download Process for fpga-tool-perf:

1. Clone from https://github.com/SymbiFlow/fpga-tool-perf
2. Cloned and prepared:
    - arachne-pnr: git 5d830dd
    - icestorm : git 542e9ef
    - nextpnr: git 7da64ee
    - symbiflow-arch-defs: git 8232130
      - followed the instructions on the ReadMe.md
      - had to install a newer version of cmake for this to work (took some time)
      - (I followed this website's instructions to do that: https://anglehit.com/how-to-install-the-latest-version-of-cmake-via-command-line/)
    - vpr: git vpr-7.0.5+ice40-v0.0.0
      - cloned from https://github.com/verilog-to-routing/vtr-verilog-to-routing
      - tried to make but didn't work due to an error that may have something to do installing libgtk-3
    - yosys: git e275692e
      - followed the instructions on the ReadMe.md
    - vivado
      - already done
3. Back to fpga-tool-perf
    - `$ git submodule init`
    - `$ git submodule update`
    - Make sure that VIVADO_SETTINGS is set pointing to vivado's setting64.sh
    - `make conda`
    - With the conda environment correctly installed, run the following to activate the environment:
      - `source env.sh`
    - Once the environment settings has been sourced, you are ready to proceed with the tests
4. I went over to symbiflow-examples directory and prepared that.
5. I also went through a Python tutorial which has already been super helpful in identifying what the python scripts are doing. 
 