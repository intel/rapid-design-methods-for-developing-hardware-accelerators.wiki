# Quartus Flow

* Copy `$HLD_ROOT/rtl/5.0.3/par/bdw_hld_top.qsf.sample` to your Quartus directory and rename it to `bdw_hld_top.qsf`
* Edit `bdw_hld_top.qsf` to set necessary variables
* Create a symbolic link in the Quartus directory 
```
ln -s $HLD_ROOT/rtl/5.0.3/par/hld_shim.sdc .
```
* In the end of `bdw_503_pr_afu_synth.qsf`, add this line:
```
source bdw_hld_top.qsf
```
* In the end of `bdw_503_pr_afu.qsf`, add this line:
```
set_global_assignment -name SDC_FILE hld_shim.sdc
```

