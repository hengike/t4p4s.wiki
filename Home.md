# How to add new test case
1. Create the p4 file in the examples folder:  
`examples/<case_name>.p4`

2. Create test file  
`examples/test-<case_name>.c`

3. Create text file for the additional data that is needed to upload the tables  
`examples/<case_name>_test_table.txt`

4. Create controller  
`src/hardware_dep/shared/ctrl_plane/dpdk_<case_name>_controller.c`  
The controller have to contain the following:
* Reading from the text file that was created in the 3. point
* Uploading the tables from the file
* Define action on default and additional actions on the tables  
The function name should be: fill_<table_name>_table

5. Extend examples.cfg with the new testcase  
`<case_name>@test              arch=dpdk hugepages=256  model=v1model smem 2cores 0ports   noeal ctr=<case_name> ctrcfg=examples/<case_name>_test_table.txt`  
**In case you use Virtual Machine: If you define 2scores you have to give the same amount for the VM**

6. Add case to makefile under  
`/src/hardware_dep/shared/ctrl_plane/ `   
`dpdk_load_balance_controller: handlers.c controller.c messages.c sock_helpers.c threadpool.c fifo.c pdk_load_balance_controller.c`  
`$(CC) $(CFLAGS) $(LIB) handlers.c controller.c messages.c sock_helpers.c threadpool.c fifo.c dpdk_load_balance_controller.c -o dpdk_load_balance_controller`

# FAQ
### Missing json file
There is some "not totally clear" JSON error when the file is missing in the runtime.
You could add a workaround to get it working until it got fixed.

`p4c-bm2-ss --p4v 16 --p4runtime-file ${OPTS[example]}.p4runtime --p4runtime-format text --toJSON ./build/.cache/${OPTS[example]}.p4.json  examples/${OPTS[example]}.p4`

Add this additional line to get it working