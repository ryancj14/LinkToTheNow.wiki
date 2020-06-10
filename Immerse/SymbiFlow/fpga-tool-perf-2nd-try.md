Download Process for fpga-tool-perf:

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
Remember to source this before running any python each time you start.

You can place the following at the end of your .bashrc file when you will be using fpga-tool-perf
```
export VIVADO_SETTINGS=${HOME}/Xilinx_2017.2/Vivado/2017.2/settings64.sh
cd ~/fpga-tool-perf 

echo "## in fpga-tool-perf mode ##"
echo
```
***
#### *3.*
With conda environment activated, run these commands:
```
pip install edalize
pip install terminaltables
pip install asciitable
pip install colorclass
pip install pandas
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
* There is no clock information in the printed statistics for this project. I'm not entirely sure why that is.
* It says `Unable to recognize Vivado version` at the end of the run. You can ignore this.
***
PS. I added a few lines of text to the fpgaperf.py file which I found helpful in seeing what is going on. You can add them as well if you would like. The lines I added are as follows and each comes before a function of a similar name or has an obvious placement:

```python
print("Parsing Arguments......")  # place at beginning of main
print("\nListing Toolchains.....")
print("\nListing Projects.......")
print("\nListing Seedables......")
print("\nChecking Environment...")
print("\nContinuing.............")  # place at end of main before run() function call
print("\nGetting Constraints....")
print("\nStarting Project.......")  # place before project() function call
print("\nRunning Project........")      
print("\nPrinting Stats.........")
print("\nWriting Metadata.......")
```
***

Now that you have an idea of what to expect from a run, go ahead and continue with these various tests with differing toolchains, projects, and boards to make sure each one works:
```
python3 fpgaperf.py --toolchain vivado --project oneblink --board basys3
python3 fpgaperf.py --toolchain vivado-yosys --project oneblink --board basys3
python3 fpgaperf.py --toolchain vpr --project oneblink --board basys3
**took only a few seconds**
python3 fpgaperf.py --toolchain vpr-fasm2bels --project oneblink --board basys3
**DID NOT WORK** =>
python3 fpgaperf.py --toolchain vpr --project baselitex --board arty
**took a long time**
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
**This one will return `vivado: false`, because vivado isn't started until an actual run**
```
***
#### *6.*

##### Running `exhaust.py`

To run a single test:
```
python3 exhaust.py --project blinky --toolchain nextpnr
```
To test every combination of project, toolchain, and board supported:
```
python3 exhaust.py
```
There is one issue. I could not get this to work right away. I had to address an error popping up deep within the env/conda directory in a file called pool.py. I added `True, ` to line 245 and now it is running. For some reason, there was an assignment, but it only assigned one of the variables that it listed, and that was the issue. However, I'm not sure if this is the best way to fix it, and I'm not sure how to solve the error for future users, because it is among the downloads in python3.7 and not in the fpga-tool-perf repo itself.
***
PS. I added a few lines of text to the exhaust.py file. You know the drill:

```python
print("Parsing Arguments......")  # place at beginning of main
print("\nGetting Tasks..........")
print("\nRunning Project........") 
print("\nCollecting Results.....")
print("\nPrinting Summary.......")
```
***
***
