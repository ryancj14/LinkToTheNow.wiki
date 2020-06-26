# FPGA-TOOL-PERF
This is the documnet for all things fpga-tool-perf.
If you are just getting started, start at the download process [here](#download-process-for-fpga-tool-perf:).

Look down [here](#fpga-tool-perf-comparison-examples) for some examples of output recieved from running fpga-tool-perf. You can compare a project run from vpr and vivado.

Look [here](#solutions-to-errors-i've-encountered) for current errors I have been running into and solutions for old ones.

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
With the conda environment correctly installed, run the following to activate the environment:
```
source env.sh
```
Place the following at the end of your .bashrc file when you will be using fpga-tool-perf
```
export VIVADO_SETTINGS=${HOME}/Xilinx_2017.2/Vivado/2017.2/settings64.sh
cd ~/fpga-tool-perf 
source env.sh 

echo "## in fpga-tool-perf mode ##"
echo
```
***
#### *3.*
With conda environment activated, run these commands:
```
conda install edalize
conda install terminaltables
conda install asciitable
conda install colorclass
conda install pandas
```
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
* There is no clock information in the printed statistics. This must be a functionality that hasn't been developed yet for the vivado toolchain.
* It says `Unable to recognize Vivado version` at the end of the run. You can ignore this.
***
PS. I added a few lines of text to the fpgaperf.py file which I found helpful in seeing what is going on. You can add them as well if you would like. The lines I added are as follows and each comes before a function of a similar name or has an obvious placement:

```python
print("Parsing Arguments........")  # place at beginning of main
print("\nListing Toolchains.......")
print("\nListing Projects.........")
print("\nListing Seedables........")
print("\nChecking Environment.....")
print("\nContinuing...............")  # place at end of main before run() function call
print("\nGetting Constraints......")
print("\nStarting Project.........")  # place before project() function call
print("\nRunning Project..........")      
print("\nPrinting Stats...........")
print("\nWriting Metadata.........")
```
***

Now that you have an idea of what to expect from a run, go ahead and continue with these various tests with differing toolchains, projects, and boards to make sure each one works:
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3
python3 fpgaperf.py --toolchain vivado-yosys --project oneblink --board basys3
python3 fpgaperf.py --toolchain vpr --project oneblink --board basys3
python3 fpgaperf.py --toolchain vpr-fasm2bels --project oneblink --board basys3
## THE ABOVE TEST DID NOT WORK AT THE TIME OF THIS WRITING ##
python3 fpgaperf.py --toolchain vpr --project baselitex --board arty
```
To verify that you have the correct conda environment active, you can run:
```
conda info --envs
```
which will give you an output:
```
# conda environments:
#
base                     /home/student/fpga-tool-perf/env/conda
fpga-tool-perf-env    *  /home/student/fpga-tool-perf/env/conda/envs/fpga-tool-perf-env
```
The one with an asterisk after the name is the currently active environment, so if fpga-tool-perf-env is not active, run `source env.sh` again to activate it.
***
#### *5.*
Try these commands as well. They should all be quick and easy. 
```
python3 fpgaperf.py --list-toolchains
python3 fpgaperf.py --list-projects
python3 fpgaperf.py --list-seedable
python3 fpgaperf.py --check-env --toolchain vpr
python3 fpgaperf.py --check-env --toolchain vivado
## This one will return "vivado: false", because 
## vivado isn't started until an actual run
```
#### *6.*
To run a single test:
```
python3 exhaust.py --project blinky --toolchain nextpnr
```
To test every combination of project, toolchain, and board supported:
```
python3 exhaust.py
```
There are a few issues. I could not get this to work right away. I had to address an error popping up deep within the env/conda directory in a file called `pool.py`. I added `True, ` to line 245 and now it is running. For some reason, there was an assignment, but it only assigned one of the variables that it listed, and that was the first issue. 
***
PS. I added a few lines of text to the `exhaust.py` file. You know the drill:

```python
print("Parsing Arguments........")  # place at beginning of main
print("\nGetting Tasks............")
print("\nRunning Project..........") 
print("\nCollecting Results.......")
print("\nPrinting Summary Table...")
```
***

One thing to keep in mind with `exhaust.py` is that it only works if there are no other builds (from `fpgaperf.py` for example) in the same directory as the `exhaust.py` builds.

# fpga-tool-perf comparison examples

I ran each of three different projects both through vpr (symbiflow) and vivado. The stats below demonstrate the differences in Clocks, Runtimes, and Resources used.

The first two projects, [Litex-Linux](#litex-linux-project) and [Picosoc](#picosoc-project), were already in the fpga-tool-perf repo. 

I added the third project, [counter](#counter-project) to the repo on my own. At the bottom of this page, I have included the [instructions](#inserting-a-new-project-into-fpga-tool-perf) on how to add a project to fpga-tool-perf.

I have also included a few of my [observations](#notes) regarding these runs.

## LITEX-LINUX Project
#### SETTINGS
Settings  | vpr         | vivado      
--------- | ----------- | ------
Design    | litex-linux_vpr_xc7_a35tcsg324-1_arty_pcf_sdc_xdc_carry-n| litex-linux_vivado_xc7_a35tcsg324-1_arty_xdc_carry-n 
Family    | xc7         | xc7
Device    | a35t        | a35t
Package   | csg324-1    | csg324-1
Project   | litex-linux | litex-linux
Toolchain | vpr         | vivado       
Strategy  | None        | None
Carry     | False       | False
Seed      | default     | default

#### VPR CLOCKS
Clock domain   | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------- | ----------- | -------------- | ---- | --------------- | --------------
sys_clk        | 57.535 MHz  | 60.002 MHz     | False| -0.715 ns       | 0.000 ns       
clk200_clk     | 244.934 MHz | 0.000 MHz      | True | 0.000 ns        | 0.000 ns
#### VIVADO CLOCKS
Clock domain   | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------- | ----------- | -------------- | ---- | --------------- | --------------
soc_pll_clk200 | 849.618 MHz | 200.000 MHz    | True | 0.000 ns        | 0.000 ns       
eth_rx_clk     | 122.175 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       
eth_tx_clk     | 107.021 MHz | 25.000 MHz     | True | 0.000 ns        | 0.000 ns       
sys_clk        | 87.835 MHz  | 60.002 MHz     | True | 0.000 ns        | 0.000 ns       

#### RUNTIMES
Stage        | Run Time (vpr) | Run Time (vivado) 
------------ | -------------- | ----------------- 
prepare      | 0.138          | 0.166             
synthesis    | 0.004          | 151.000           
optimization | N/A            | 17.000            
packing      | 0.004          | N/A               
placement    | 0.004          | 35.000            
routing      | 0.004          | 37.000            
fasm         | 0.004          | N/A               
checkpoint   | 0.004          | N/A               
bitstream    | 0.004          | 23.000            
reports      | N/A            | 8.000             
total        | 0.163          | 382.822           
nop          | 0.003          | 0.003             
fasm2bels    | N/A            | N/A               

#### RESOURCES
Resource | Used (vpr) | Used (vivado) 
-------- | ---------- | ------------- 
BRAM     | 85         | 81.0          
CARRY    | 325        | 260           
DFF      | 5271       | 4883          
GLB      | N/A        | N/A           
IOB      | 89         | 89            
LUT      | 7705       | 6207          
PLL      | 1          | 1             

***
***

## PICOSOC Project
#### SETTINGS
Settings  | Value (vpr)  | Value (vivado)
--------- | ------------ | --------------
Design    | picosoc-wrap_vpr_xc7_a35tcpg236-1_basys3_pcf_sdc_carry-n | picosoc-wrap_vivado_xc7_a35tcpg236-1_basys3_xdc_carry-n
Family    | xc7          | xc7
Device    | a35t         | a36t
Package   | cpg236-1     | cpg236-1
Project   | picosoc-wrap | picosoc-wrap
Toolchain | vpr          | vivado
Strategy  | None         | None
Carry     | False        | False
Seed      | default      | default

#### VPR CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
------------ | ----------- | -------------- | ---- | --------------- | --------------
clk          | 60.981 MHz  | 0.000 MHz      | unknown | 0.000 ns     | 0.000 ns      
#### VIVADO CLOCKS
Clock domain | Actual freq | Requested freq | Met? | Setup violation | Hold violation
-------------| ----------- | -------------- | ---- | --------------- | --------------
clk          | 107.043 MHz | 100.000 MHz    | True | 0.000 ns        | 0.000 ns

#### RUNTIMES
Stage        | Run Time (vpr) | Run Time (vivado)
------------ | -------------- | -----------------
prepare      | 0.154          | 0.144
synthesis    | 0.007          | 125.000
optimization | N/A            | 15.000
packing      | 0.005          | N/A
placement    | 0.005          | 17.000
routing      | 0.005          | 38.000
fasm         | 0.005          | N/A
checkpoint   | N/A            | N/A
bitstream    | 0.007          | 19.000
reports      | N/A            | N/A
total        | 0.188          | 325.967
nop          | 0.004          | 0.004
fasm2bels    | N/A            | N/A

#### RESOURCES
Resource | Used (vpr) | Used (vivado)
-------- | ---------- | -------------
BRAM     | 3          | 2
CARRY    | 279        | 184
DFF      | 1361       | 1387
GLB      | N/A        | N/A
IOB      | 35         | 35
LUT      | 2893       | 2777
PLL      | 0          | 0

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

#### RUNTIMES
Stage        | Run Time (vpr) | Run Time (vivado)
------------ | -------------- | -----------------
prepare      | 0.897          | 0.156
synthesis    | 0.012          | 29.000
optimization | N/A            | 10.000
packing      | 0.007          | N/A
placement    | 0.008          | N/A
routing      | 0.005          | 16.000
fasm         | 0.004          | N/A
checkpoint   | N/A            | N/A
bitstream    | 4.450          | 16.000
reports      | N/A            | N/A
total        | 5.382          | 170.435
nop          | 0.021          | 0.002
fasm2bels    | N/A            | N/A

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

With these project runs, there are a few things I have learned.

1. the symbiflow/vpr toolchain is many many times faster than vivado.
2. the vivado toolchain uses resources more effectively. In the linux-litex project for example, fitting into 6207 luts, what vpr needed 7705 luts to do.

Both of these observations make sense and verify things that I've learned from my professors over the course of my time in the immerse program.


I would like to learn more about the clocks, and why they are the way they are. (specifically why vivado would generate four clocks and vpr would generate only two for the litex-linux project).

***
***
***

# Inserting a New Project into fpga-tool-perf

Ok, I actually succeeded in inserting a new project into fpga-tool-perf and getting it to work, so that is awesome. I added the counter project from the symbiflow-examples repo. These were the steps I took to do it.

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
python3 fpgaperf.py --project counter --toolchain vivado-yosys
```

There may be errors if your `.xdl` file has the wrong syntax. Modify, debug, and run until it works, and you are done.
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

`--project` - Which project will be built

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
These arguments enhance or change the normal run.

`--verbose` - does not actually do anything at this point, but if the functionality was added, it would probably provide a more detailed explanation of what is happening durin each step.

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
**Solution:** have_exec is defined in fpgaperf.py. (It got moved to utils.py and then imported into both symbiflow.py and vivado.py)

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

I actually changed the default for the argument `--out-prefix` to `build/_exhaust-runs` instead of just build. I think this completely solves the problem. I will try to push this change up to fpga-tool-perf.

***

`test_all.py` is not working.

**Solution**: `test_all.py` is not needed. `Exhaust.py` essentially tests all builds.

# Current Errors

```
python3 fpgaperf.py --toolchain vpr-fasm2bels --project oneblink --board basys3
```
