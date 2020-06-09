# fixing/working through errors

So far, I've been able to run fpgaperf.py with the vivado, vpr, and vivado-yosys toolchains. One error I encountered when trying to run the --check-env option is that it ran until it reached a have_exec() function that it says is undefined. Was that defined previously and then removed. Is there any way to get this to run properly, as it seems useful. 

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

More:
There is a run.py mentioned in the ReadMe.md but I don't see it anywhere in the repository.


@acomodi Exhaust.py (test-running each combination of project, toolchain, and board) was not working for me until I modified the pool.py file deep in the file structure. This was the error I was getting: 
File "/home/student/fpga-tool-perf/env/conda/envs/fpga-tool-perf-env/lib/python3.7/multiprocessing/pool.py", line 748, in next
    raise value
IndexError: tuple index out of range
I don't know why the python3.7 directory would be causing the issue. Is this something that needs to be added to the ReadMe.md or is it working fine for everyone else?

