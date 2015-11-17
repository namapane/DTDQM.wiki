Job submission is done with scripts in [test/fillTree](https://github.com/namapane/DTDQM/tree/master/DTOfflineAnalysis/test/fillTree).

The job configuration is [fillDTTree_rereco.py](https://github.com/namapane/DTDQM/blob/master/DTOfflineAnalysis/test/fillTree/fillDTTree_rereco.py).

Scripts:
* `batch.py`: create job folders, splitting the file list that must be fully included in `fillDTTree_rereco.py`.
* `resubmit.csh`: submit jobs. 
* `checkProd.csh`: checks jobs and move away folders with failed jobs. **IMPORTANT: must be run only after all jobs are completed!** The script also creates a chain script (chain.h) for the present location (so it must be rerun if the production folder is archived on a local disk)

