Download Process for fpga-tool-perf:

1. Clone from https://github.com/SymbiFlow/fpga-tool-perf
2. Cloned and prepared:
    - arachne-pnr: git 5d830dd
    - iCEcube2: release 2017.08.27940
      - Unable to install yet. Once you create an account it takes some time (up to 2 business days) for you to actually gain access to downloading the programs. This applies to Radiant as well (same account).
      - It does look like this needs to be installed before continuing. This is the website to install it from when I have proper access (http://www.latticesemi.com/iCEcube2)
    - icestorm : git 542e9ef
    - nextpnr: git 7da64ee
    - Radiant: release 1.0.0.350.6
      - Had to go to this website after a few days to get a license to use this software. (http://www.latticesemi.com/Support/Licensing/DiamondAndiCEcube2SoftwareLicensing/Radiant)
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
4. 
5.
 