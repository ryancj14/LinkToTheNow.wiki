# fpga-tool-perf comparison examples

I ran each of three different projects both through vpr (symbiflow) and vivado. The stats below demonstrate the differences in Clocks, Runtimes, and Resources used.

The first two projects, [Litex-Linux](#litex-linux-project) and [Picosoc](#picosoc-project), were already in the fpga-tool-perf repo. 

I added the third project, [counter](#counter-project) to the repo on my own. At the bottom of this page, I have included the [instructions](#inserting-a-new-project-into-fpga-tool-perf) on how to add a project to fpga-tool-perf.

I have also included a few [observations](#notes) regarding these runs.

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

# Inserting a New Project into fpga-tool-perf

Ok, I actually succeeded in inserting a new project into fpga-tool-perf and getting it to work, so that is awesome. I added the counter project from the symbiflow-examples repo. These were the steps I took to do it.

#### *Part 1.*
Add a folder within /home/student/fpga-tool-perf/src under the title of the project. For example, if the name of your project was counter:
```
cd ~/fpga-tool-perf/src
mkdir counter
cd counter
```
Then add a `constr` folder and as many verilog and memory files as needed. Then, within the `constr` folder, add the projects .pcf and .xdl files under the name of the board it uses.
```
touch counter.v
mkdir 
touch constr/basys3.pcf
touch constr/basys3.xdl
```
Fill those files with the verilog code, and the xdl or pcf code. If you don't have both of these, you can use one to work out the code of the other. You can look at the other projects for examples of how the .xdl and .pcf code correspond. This is what I did to make the counter.xdl

#### *Part 2.*
Then I created a counter.json file within the projects folder, copying the contents of another .json file and modifying it to match the counter specs, including pointing it to the counter.v and basys3.pcf files. 

...

#### *Part 3.*
Test it with vpr and verilog.
```
python3 
...
```
