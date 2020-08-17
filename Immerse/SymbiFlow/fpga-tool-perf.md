# FPGA-TOOL-PERF
This is the document for all things fpga-tool-perf.

#### UPDATE: Most all of what you see here can now be found in the fpga-tool-perf wiki, and in a more understandable format. Check that out: https://github.com/SymbiFlow/fpga-tool-perf/wiki

If you are just getting started, start at the download process [here](#download-process-for-fpga-tool-perf:).

Look down [here](#fpga-tool-perf-comparison-examples) for some examples of output recieved from running fpga-tool-perf. You can compare a project run from vpr and vivado. This is not found in the repo's wiki.

Look [here](#solutions-to-errors-i've-encountered) for current errors I have been running into and solutions for old ones. This is not found in the repo's wiki.

## Download Process for fpga-tool-perf:

#### *1.* 
```
cd
git clone https://github.com/SymbiFlow/fpga-tool-perf
cd ~/fpga-tool-perf/
make conda
```
***
#### *2.*
With the conda environment correctly installed, run the following (from within the fpga-tool-perf directory) to activate the environment:
```
source env.sh
```
You may consider inserting the following at the end of your .bashrc file when you will be using fpga-tool-perf:
```
export VIVADO_SETTINGS=${HOME}/Xilinx_2017.2/Vivado/2017.2/settings64.sh
cd ~/fpga-tool-perf 
source env.sh 

echo "## in fpga-tool-perf mode ##"
echo
```
But either way, make sure you do export the location of the `setting64.sh` file as `VIVADO_SETTINGS` as shown above.
***
#### *3.*
With the conda environment activated, run this command:
```
pip install -r conf/requirements.txt
```
For some reason, the make process fails to finish this on its own, but I see a Pull Request open that may fix this.
***
#### *4.*
Run tests to your heart's content:

Here is a good one to start with: 
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board arty
```
Some things to note:
* `Writing to build/oneblink_vivado_xc7_a35tcsg324-1_arty_xdc_carry-n`
    * Go to this directory after the run and look at meta.json. This is where the details of the run are recorded in json format.
* There is no clock information in the printed statistics of this specific project. Processing vivado toolchain's output may need some improvement.

Now that you have an idea of what to expect from a run, go ahead and continue with these various tests with differing toolchains, projects, and boards to make sure each one works:
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3
python3 fpgaperf.py --toolchain vivado-yosys --project oneblink --board basys3
python3 fpgaperf.py --toolchain vpr --project oneblink --board basys3
python3 fpgaperf.py --toolchain vpr-fasm2bels --project oneblink --board basys3
## THE ABOVE TEST DID NOT WORK AT THE TIME OF THIS WRITING ##
python3 fpgaperf.py --toolchain vpr --project baselitex --board arty
```
Run with `--verbose` to more easily debug any errors

>To verify that you have the correct conda environment active, you can run:
>```
>conda info --envs
>```
>which will give you an output:
>```
># conda environments:
>#
>base                     /home/student/fpga-tool-perf/env/conda
>fpga-tool-perf-env    *  /home/student/fpga-tool-perf/env/conda/envs/fpga-tool-perf-env
>```
>The one with an asterisk after the name is the currently active environment, so if fpga-tool-perf-env is not active, run `source env.sh` again to activate it.
***
#### *5.*
Try these commands as well. They should all be quick and possibly useful if you look into what they do below. 
```
python3 fpgaperf.py --list-toolchains
python3 fpgaperf.py --list-projects
python3 fpgaperf.py --list-seedable
python3 fpgaperf.py --check-env --toolchain vpr
python3 fpgaperf.py --check-env --toolchain vivado
## This one will return "vivado: false", because 
## vivado isn't started until an actual run
```
***
#### *6.*
To run a single test:
```
python3 exhaust.py --project blinky --toolchain nextpnr
```
To test every combination of project, toolchain, and board supported:
```
python3 exhaust.py
```

Run with `--verbose` to more easily debug any errors

# fpga-tool-perf comparison examples

I ran each of three different projects both through vpr (symbiflow) and vivado. The stats below demonstrate the differences in Clocks, Runtimes, and Resources used.

The first two projects, [Litex-Linux](#litex-linux-project) and [Picosoc](#picosoc-project), were already in the fpga-tool-perf repo. 

I added the third project, [counter](#counter-project) to the repo on my own. At the bottom of this page, I have included the [instructions](#inserting-a-new-project-into-fpga-tool-perf) on how to add a project to fpga-tool-perf.

I have also included a few of my [observations](#notes) regarding these runs.

## LITEX-LINUX Project
#### SETTINGS
Settings  | vpr         | vivado      | yosys-vivado     
--------- | ----------- | ----------- | ------------
Design | litex-linux_vpr_xc7_a35tcsg324-1_arty_pcf_sdc_xdc_carry-n | litex-linux_vivado_xc7_a35tcsg324-1_arty_xdc_carry-n | litex-linux_yosys-vivado_xc7_a35tcsg324-1_arty_xdc_carry-n
Family    | xc7         | xc7         | xc7
Device    | a35t        | a35t        | a35t
Package   | csg324-1    | csg324-1    | csg324-1
Project   | litex-linux | litex-linux | litex-linux
Toolchain | vpr         | vivado      | yosys-vivado
Strategy  | None        | None        | None
Carry     | False       | False       | False
Seed      | default     | default     | default

#### VPR CLOCKS
Clock domain   | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------- | ----------- | -------------- | ---- | --------------- | --------------
| sys_clk      | 56.270 MHz  | 60.002 MHz     | False   | -1.105 ns       | 0.000 ns       |
| clk200_clk   | 227.871 MHz | 0.000 MHz      | unknown | 0.000 ns        | 0.000 ns       |
#### VIVADO CLOCKS
Clock domain   | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------- | ----------- | -------------- | ---- | --------------- | --------------
soc_pll_clk200 | 849.618 MHz | 200.000 MHz    | True | 0.000 ns        | 0.000 ns       
eth_rx_clk     | 122.175 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       
eth_tx_clk     | 107.021 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       
sys_clk        | 87.835 MHz  | 60.002 MHz     | True | 0.000 ns        | 0.000 ns
#### YOSYS-VIVADO CLOCKS
Clock domain   | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------- | ----------- | -------------- | ---- | --------------- | --------------
 soc_pll_clk200 | 330.033 MHz | 200.000 MHz    | True | 0.000 ns        | 0.000 ns       |
| eth_rx_clk     | 159.872 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       |
| eth_tx_clk     | 148.456 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       |
| sys_clk        | 125.063 MHz | 60.002 MHz     | True | 0.000 ns        | -0.172 ns      |

#### RUNTIMES
Stage        | Run Time (vpr) | Run Time (vivado) | Run Time (yosys-vivado)
------------ | -------------- | ----------------- | -----------------
prepare      | 0.092          | 0.207             | 0.103
synthesis    | 128.670        | 126.000           | 112.710
optimization | N/A            | 13.000            | 12.000 
packing      | 95.650         | N/A               | N/A
placement    | 113.470        | 28.000            | 31.000 
routing      | 501.770        | 29.000            | 31.000 
fasm         | 82.254         | N/A               | N/A 
checkpoint   | N/A            | N/A               | 14.000
bitstream    | 115.374        | 19.000            | 22.000
reports      | N/A            | 5.000             | N/A
total        | 1243.399       | 318.960           | 222.710
nop          | 0.002          | 0.002             | 0.003
fasm2bels    | N/A            | N/A               | N/A

#### RESOURCES
Resource | Used (vpr) | Used (vivado) | Used (yosys-vivado)
-------- | ---------- | ------------- | -------------------
BRAM     | 85         | 81.0          | 85
CARRY    | 325        | 260           | 323
DFF      | 5271       | 4883          | 5284
GLB      | N/A        | N/A           | N/A
IOB      | 89         | 89            | 92 
LUT      | 10985      | 6207          | 9650
PLL      | 1          | 1             | 1

***
***

## PICOSOC Project
#### SETTINGS
Settings  | Value (vpr)  | Value (vivado) | Value (yosys-vivado)
--------- | ------------ | -------------- | --------------------
Design | picosoc-wrap_vpr_xc7_a35tcpg236-1_basys3_pcf_sdc_carry-n | picosoc-wrap_vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n | picosoc-wrap_yosys-vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n
Family    | xc7          | xc7            | xc7
Device    | a35t         | a36t           | a36t
Package   | cpg236-1     | cpg236-1       | cpg236-1
Project   | picosoc-wrap | picosoc-wrap   | picosoc-wrap
Toolchain | vpr          | vivado         | yosys-vivado
Strategy  | None         | None           | None
Carry     | False        | False          | False
Seed      | default      | default        | default

#### VPR CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
------------ | ----------- | -------------- | ---- | --------------- | --------------
clk          | 60.981 MHz  | 0.000 MHz      | unknown | 0.000 ns     | 0.000 ns      
#### VIVADO CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------| ----------- | -------------- | ---- | --------------- | --------------
clk          | 107.043 MHz | 100.000 MHz    | True | 0.000 ns        | 0.000 ns
#### YOSYS-VIVADO CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------| ----------- | -------------- | ---- | --------------- | --------------
clk          | 104.351 MHz | 100.000 MHz    | True | 0.000 ns        | 0.000 ns       |

#### RUNTIMES
Stage        | Run Time (vpr) | Run Time (vivado) | Run Time (yosys-vivado)
------------ | -------------- | ----------------- | --------
prepare      | 0.089          | 0.103             | 0.141
synthesis    | 44.750         | 67.000            | 31.050 
optimization | N/A            | 11.000            | 11.000
packing      | 35.330         | N/A               | N/A
placement    | 27.400         | 11.000            | 14.000
routing      | 34.150         | 25.000            | 23.000
fasm         | 32.574         | N/A               | N/A
checkpoint   | N/A            | N/A               | N/A
bitstream    | 29.611         | 9.000             | 11.000
reports      | N/A            | N/A               | N/A
total        | 281.454        | 192.785           | 90.050 
nop          | 0.003          | 0.002             | 0.002
fasm2bels    | N/A            | N/A               | N/A

#### RESOURCES
Resource | Used (vpr) | Used (vivado) | Used (yosys-vivado)
-------- | ---------- | ------------- | -------------------
BRAM     | 3          | 2             | 3
CARRY    | 279        | 184           | 243
DFF      | 1361       | 1387          | 1367
GLB      | N/A        | N/A           | N/A
IOB      | 35         | 35            | 35
LUT      | 4077       | 2777          | 3822
PLL      | 0          | 0             | 0

***
***

### COUNTER Project
Settings  | Value (vpr) | Value (vivado)
--------- | ------------| --------------
Design | counter_vpr_xc7_a35tcpg236-1_basys3_pcf_carry-n | counter_vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n
Family    | xc7         | xc7
Device    | a35t        | a36t
Package   | cpg236-1    | cpg236-1
Project   | counter     | counter
Toolchain | vpr         | vivado
Strategy  | None        | None
Carry     | False       | False
Seed      | default     | default

#### VPR CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
------------ | ----------- | -------------- | ---- | --------------- | --------------
virtual_io_clock | 121.807 MHz | 0.000 MHz  | False | -8.210 ns      | 0.000 ns     
bufg             | 188.149 MHz | 0.000 MHz  | False | -5.315 ns      | 0.000 ns        
#### VIVADO CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------| ----------- | -------------- | ---- | --------------- | --------------

#### RESOURCES
Resource | Used (vpr) | Used (vivado)
-------- | ---------- | -------------
BRAM     | 0          | 0
CARRY    | 7          | 7
DFF      | 26         | 26
GLB      | N/A        | N/A
IOB      | 33         | 33
LUT      | 5          | 4
PLL      | 0          | 0
***
***

### Notes

With these project runs, there are a few things I have taken note of:

1. the symbiflow/vpr toolchain is many many times faster than vivado.
2. the vivado toolchain uses resources more effectively. In the linux-litex project for example, fitting into 6207 luts, what vpr needed 7705 luts to do.

Both of these observations verify things that I've learned from my professors over the course of my time in the immerse program.

I would like to learn more about the clocks, and why they are the way they are. (specifically why vivado would generate four clocks and vpr would generate only two for the litex-linux project and why there is no requested frequency - or a requested frequency of zero - for some vpr clocks).

Upon consulting with @acomodi through slack, he shared a few useful things with me concerning the clocks:

1. So, VPR is not actually able to get the eth clocks because those do not get into the clock network. They come from IOPADs that are not connected to any BUFGCTRL, therefore they are unseen by VPR. We could add BUFGCTRLs there, but the problem is that, if we reconvert the obtained bitstream into the placed and routed equivalent in HDL and run that through Vivado, vivado complains about the fact that a clock region has way too many clocks and fails. (This explains the difference in the number of clocks between vpr and vivado)

2. Getting 0MHz for the requested frequency is most probably a results parsing bug.
***
***
***

## Inserting a New Project into fpga-tool-perf

I succeeded in inserting a new project into fpga-tool-perf and getting it to work. I added the counter project from the symbiflow-examples repo. These were the steps I took to do it.

#### *Part 1.*
Add a folder within /home/student/fpga-tool-perf/src under the title of the project. For example, if the name of your project was counter:
```
cd ~/fpga-tool-perf/src
mkdir counter
cd counter
```
Then add a `constr` folder and as many verilog and memory files as needed. Then, within the `constr` folder, add the project's `.pcf` and `.xdl` files under the name of the board it uses.
```
touch counter.v
mkdir constr
touch constr/basys3.pcf
touch constr/basys3.xdl
```
Fill those files with the verilog code, and the xdl or pcf code. If you don't have both of these, you can use one to work out the code of the other. You can look at the other projects for examples of how the `.xdl` and `.pcf` code correspond. This is what I did to make the `counter.xdl`.

#### *Part 2.*
Within the `projects` directory, create a `.json` file under the name of the project. Copy the contents of another project's `.json` file and modify it to match your project's specs. It will look like this:
```json
{
    "srcs": [
        "src/counter/counter_basys3.v"
        ],
    "top": "top",
    "name": "counter",
    "clocks": {
        "clk": 10.0
    },
    "toolchains": {
        "vpr": {
            "basys3": ["basys3.pcf"]
        },
        "vpr-fasm2bels": {
            "basys3": ["basys3.pcf"]
        },
        "vivado": {
            "basys3": ["basys3.xdc"]
        },
        "vivado-yosys": {
            "basys3": ["basys3.xdc"]
        }
    }
}
```

#### *Part 3.*
Test it with vpr and verilog. For example:
```
python3 fpgaperf.py --project counter --toolchain vpr --board basys3
python3 fpgaperf.py --project counter --toolchain vivado --board basys3
python3 fpgaperf.py --project counter --toolchain vivado-yosys --board basys3
```

There may be errors if your `.xdl` or `.pcf` files have the wrong syntax. Modify, debug, and run until it works, and you are done.
***
***

# `fpgaperf.py`

Running `fpgaperf.py` is pretty simple, but there are lots of arguments you can give it to change things about how it completes the process.

Only three of the fifteen arguments are required for the normal run. If you run `python3 fpgaperf.py` with no arguments, you will get this message:
```
fpgaperf.py: error: --board argument required
fpgaperf.py: error: --toolchain argument required
fpgaperf.py: error: --project argument required
```

`--board` - Which board will be used

`--toolchain` - Which toolchain will be used

`--project` - Which project will be built on the specified board by the specified toolchain

***
#### Other Arguments
These are arguments you can use to do something other than the normal run, and each is pretty straightforward:
 
`--check-env` - Iterates through each toolchain and checks if it's in fpga-tool-perf and able to be run. To check just one, specify the toolchain with the `--toolchain` argument.
(Note: Even if the vivado toolchain works, it will say `vivado: false`, because it exists outside of fpga-tool-perf)

`--list-toolchains` - lists all toolchains

`--list-projects` - lists all projects in the projects directory.

`--list-seedable` - list those toolchains that are compatible with `--seed`. 

***

#### Extra Arguments
These arguments enhance/modify the normal run.

`--verbose` - turns on a logger that prints messages during the run, helping the user to know what steps are happening (and during which step an error may be occuring)

`--overwrite` - does not actually do anything at this point, but if the functionality was added, it would likely overwrite any build of same project/toolchain/board/name as this one.

`--params_file` - 

`--params_string` - 

`--strategy` - 

`--carry` - 

`--no-carry` - 

`--seed` - Specifies a seed for the random factors of the run for vpr. If you want a better picture of a project's runtime and stats, try running the same project multiple times with different seeds and take the averages.

***
#### Directory Arguments

`--out-prefix` - This argument changes the folder to which you save the build details. The default is the build directory. But if you put `--out-prefix bad`, then it will save the project files to the `~/fpga-tool-perf/bad` directory. This looks like a great way to split up project runs into organized categories.

`--out-dir` - Instead of changing just the folder to place the directory in, this argument becomes the entire path from the fpga-tool-perf directory. However, if you want your directory inside another directory and the outside directory has not been created, you must use both --out-prefix and --out-dir.

**Ex**:
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3 --out-dir practice_build/firstrun --out-prefix practice_build
```
will successfully build your project in ~/fpga-tool-perf/practice_build/firstrun.

This will be super helpful to know where to find your own files and organize them how you would like. 

The projects are usually built within the `build` directory and the name of the folder within `build` is generated by all the settings of the run and ends up being very long. However, these settings are easily accessed, so it might be better to name the folders with shorter titles using the `--out-dir`, for easier navigating.

***

#### Build Arguments

The two commands below allow you to keep multiple copies of the same build and compare them to one another. This would be especially helpful if you were to update one of the symbiflow tools and could then compare your old build to a new build under a different name.

`--build_type` - gives the project a name

`--build` - gives the project a number (really just another name). 

**Ex**: 
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3 --build_type justforfun --build 2
```
saves the file to the name:
```
oneblink_vivado_xc7_a35tcpg236-1_basys3_justforfun_2_xdc_carry-n
```
***

# Solutions to Errors I've encountered

One error I encountered when trying to run the **--check-env** option is that it ran until it reached a have_exec() function that it says is undefined. Was that defined previously and then removed? Is there any way to get this to run properly?

The command I ran was:
```
python3 fpgaperf.py --check-env --toolchain vpr
```
and the error ends with:
```
File "/home/student/fpga-tool-perf/symbiflow.py", line 408, in check_env
    'yosys': have_exec('yosys'),
NameError: name 'have_exec' is not defined
```
**Solution:** have_exec is defined in fpgaperf.py. (It got moved to utils.py and then imported into both symbiflow.py and vivado.py). Fixed by a pull request.

***

`Exhaust.py` (test-running each combination of project, toolchain, and board) is not working. 

I modified the `pool.py` file deep in the file structure. This was the error I was getting: 
```
File "/home/student/fpga-tool-perf/env/conda/envs/fpga-tool-perf-env/lib/python3.7/multiprocessing/pool.py", line 748, in next
    raise value
IndexError: tuple index out of range
```
I don't know why the python3.7 directory would be causing the issue. 

Now an error comes up at the very end of the run, during the `Printing Summary Table...` step.

```
100%|██████████████████████████████████████████████████████████████████████| 41/41 [1:37:28<00:00, 142.64s/test]

Printing Summary Table...
Traceback (most recent call last):
  File "exhaust.py", line 158, in <module>
    main()
  File "exhaust.py", line 150, in main
    result = print_summary_table(args.out_prefix, args.build_type, args.build)
  File "exhaust.py", line 49, in print_summary_table
    row = list((re.match(pattern, build)).groups())
AttributeError: 'NoneType' object has no attribute 'groups'
```

**Solution**: The table has trouble parsing through the names of runs. Turns out the fix is to make sure that there are no other builds (like from `fpgaperf.py`) in the folder where `exhaust.py` is writing its builds to.

I actually changed the default for the argument `--out-prefix` to `build/_exhaust-runs` instead of just build. I think this completely solves the problem. I have now successfully pushed this change up to fpga-tool-perf.

***

`test_all.py` is not working.

**Solution**: `test_all.py` is not needed. `Exhaust.py` tests all builds.

***

There are packages that should be installed by pip during the creation of the conda environment (as specified in the conf/requirements.txt file, but for some reason, it isn't recognized as being installed).

**Solution:** This has since been addressed in a pull request.
***

Upon redownloading `fpga-tool-perf`, the vpr toolchain is not working. This may have been the case the first time too, but I can't figure out how to get it working this time. I had Mason download it and it worked just fine for him (except for that the vpr toolchain was taking much longer than the vivado toolchain, which is not how it is supposed to be)

**Solution:** The problem was I didn't have enough RAM and so it ran out of space mid-run and aborted. You probably need at least 8 GB of RAM to run SymbiFlow.

# Q&A

While trying to find a way to test older versions of SymbiFlow, I looked through a lot of the way that fpga-tool-perf runs the make file and generates a conda environment. However, I found out that it would be very difficult to implement at this point, and @acomodi comfirmed this:

**Question:**
Is there a way to test an older version of SymbiFlow with fpga-tool-perf, to compare the runtimes of then to now? It seems like that would be a useful feature, especially to see how much the tools are improving as more work is done on them.

**Answer:** So, currently symbiflow and vpr are under developement regarding the ways to run the symbiflow toolchain.
Currently, changing to a previous version of symbiflow would be rather tricky
Once things are more stable, I think this is something we'll enable
as it is actually a good thing to check the trends of the tool
***

Also, I was looking through wrapper.py and asked:

**Question:** What are wrappers and what does wrapper.py do?

**Answer:** I haven't yet used that code, for what I know it was originally intended to have an automatic way to generate modules to wrap certain designs (e.g. picosoc, vexriscv, etc), but I do not have any more detailed info about that.
We are not making use of those currently

----------------------------------
Initially created by Ryan Johnson, July 2020.