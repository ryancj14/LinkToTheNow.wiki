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
      - tried to `make` but didn't work due to an error
      - upon trying again, it is now working. Probably just needed the newer version of cmake that I installed to get symbiflow-arch-defs to work
    - yosys: git e275692e
      - followed the instructions on the ReadMe.md
    - vivado
      - already done
3. Back to fpga-tool-perf
    - `git submodule init`
    - `git submodule update`
    - Make sure that VIVADO_SETTINGS is set pointing to vivado's setting64.sh
    - `make conda`
    - With the conda environment correctly installed, run the following to activate the environment:
      - `source env.sh`
    - Once the environment settings has been sourced, you are ready to proceed with the tests
4. I also went through a Python tutorial which has already been super helpful in identifying what the python scripts are doing. 
5. Run the following code to finalize the process:
```python
conda activate
pip install edalize
pip install terminaltables
pip install asciitables
pip install colorclass
pip install pandas
conda deactivate
```
6. Next I ran some tests and made sure everything was working. I spent a lot of time going through each line of code on the fpgaperf.py and the function calls from there and added some lines of text to help me navigate it and fully understand it.
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board arty
```
Alright, it took me a while, but I found the directory where the *writing metadata* process writes all of the data to. It is located in fpga-tool-perf/build/[*project_run_name*] in a file called *meta.json* which is actually where it explicitly tells you it will be after it starts the project. Wow.

This file contains all of the details of this specific run of the project, notably including the runtimes and everything else that is printed during the *printing stats* part of the process

After it starts writing metadata, it prints a line of text saying `Unable to recognize Vivado version` and upon seeing the meta.json file, it has the text:
```
"versions": {
    "vivado": "unknown"
},
```
but I don't think that's going to be a problem. I may look into it further later.
```
python3 fpgaperf.py --toolchain vpr --project oneblink --board basys3
```
This above command is not working yet. I'll have to look into it later. It says it can't find an edalize.symbiflow file. I've looked into it a little bit, but I'm still unsure where to go on this issue.

Next I'm going to try to git clone edalize and see if that makes a difference on the earlier command, but it probs won't... It didn't, until I did git checkout d291339, a diffferent commit that did have a edalize/symbiflow.py in it. But that actually didn't make it work. It's just spitting out new errors now. Baby steps. I'll work on other stuff for a while to give my brain time to recover from this one.
***

Running yosys-vivado vs. pure vivado
```
python3 fpgaperf.py --toolchain vivado-yosys --project oneblink --board basys3
```
```
===============================
Setting
===============================

+-----------+-----------------------------------------------------------+
| Settings  | Value                                                     |
+-----------+-----------------------------------------------------------+
| Design    | oneblink_yosys-vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n |
| Family    | xc7                                                       |
| Device    | a35t                                                      |
| Package   | cpg236-1                                                  |
| Project   | oneblink                                                  |
| Toolchain | yosys-vivado                                              |
| Strategy  | None                                                      |
| Carry     | False                                                     |
| Seed      | default                                                   |
+-----------+-----------------------------------------------------------+

===============================
Clocks
===============================

+--------------+-------------+----------------+------+-----------------+----------------+
| Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation |
+--------------+-------------+----------------+------+-----------------+----------------+

===============================
Toolchain Run-Times
===============================

+--------------+--------------------+
| Stage        | Run Time (seconds) |
+--------------+--------------------+
| prepare      | 1.906              |
| synthesis    | 8.880              |
| optimization | 13.000             |
| packing      | N/A                |
| placement    | N/A                |
| routing      | 19.000             |
| fasm         | N/A                |
| checkpoint   | 6.000              |
| bitstream    | 28.000             |
| reports      | N/A                |
| total        | 74.880             |
| nop          | 0.003              |
| fasm2bels    | N/A                |
+--------------+--------------------+

===============================
FPGA resource utilization
===============================

+----------+------+
| Resource | Used |
+----------+------+
| BRAM     | 0    |
| CARRY    | 6    |
| DFF      | 24   |
| GLB      | N/A  |
| IOB      | 2    |
| LUT      | 1    |
| PLL      | 0    |
+----------+------+
```
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3
```
```
===============================
Setting
===============================

+-----------+-----------------------------------------------------+
| Settings  | Value                                               |
+-----------+-----------------------------------------------------+
| Design    | oneblink_vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n |
| Family    | xc7                                                 |
| Device    | a35t                                                |
| Package   | cpg236-1                                            |
| Project   | oneblink                                            |
| Toolchain | vivado                                              |
| Strategy  | None                                                |
| Carry     | False                                               |
| Seed      | default                                             |
+-----------+-----------------------------------------------------+

===============================
Clocks
===============================

+--------------+-------------+----------------+------+-----------------+----------------+
| Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation |
+--------------+-------------+----------------+------+-----------------+----------------+

===============================
Toolchain Run-Times
===============================

+--------------+--------------------+
| Stage        | Run Time (seconds) |
+--------------+--------------------+
| prepare      | 4.566              |
| synthesis    | 27.000             |
| optimization | 9.000              |
| packing      | N/A                |
| placement    | N/A                |
| routing      | 15.000             |
| fasm         | N/A                |
| checkpoint   | N/A                |
| bitstream    | 13.000             |
| reports      | N/A                |
| total        | 150.065            |
| nop          | 0.005              |
| fasm2bels    | N/A                |
+--------------+--------------------+

===============================
FPGA resource utilization
===============================

+----------+------+
| Resource | Used |
+----------+------+
| BRAM     | 0    |
| CARRY    | 6    |
| DFF      | 24   |
| GLB      | N/A  |
| IOB      | 2    |
| LUT      | 1    |
| PLL      | 0    |
+----------+------+
```
This shows that yosys-vivado combo is almost twice as fast as pure vivado according to the total run time, but the fpga resource utilization is exactly the same for both, likely because they both use vivado to finish the job.
```
python3 fpgaperf.py  --list-toolchains
```
This one worked great. It just lists the available toolchains you can use with fpga-tool-perf
```
python3 fpgaperf.py --check-env --toolchain vpr
```
This one is not working for any given toolchain, there is an error because vivado.py or vpr.py or whatever it might be calls a have_exec() which is apparently undefined.
```
File "/home/student/fpga-tool-perf/vivado.py", line 139, in check_env
    'vivado': have_exec('vivado'),
NameError: name 'have_exec' is not defined
```
So yup, that's another issue
```
python3 fpgaperf.py  --list-projects
```
This one works great, just listing the projects you can choose from to test.