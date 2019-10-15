### Auto-NURM script

In order to have a full automation of the procedure of error detection in the pipelines, we created `auto-peds.py` script.
Actually, we defined an automation from the first step, execution of the pipelines through Docker and Boutiques, to the error recognition process iteratively.
`auto-peds.py` creates a json file contains of all the processes which create error in the pipeline finally.

### Running the script:

```
usage: auto_peds output_directory [-c VERIFY_CONDITION] [-r VERIFY_OUTPUT] [-s SQLITE_DB] [-o PEDS_OUTPUT]
                 [-m CAPTURE_MODE] [-p CAP_CONDITION] [-d DESCRIPTOR] [-i INVOCATION] [-d2 DESCRIPTOR_COND2] [-i2 INVOCATION_COND2]

output_directory,             Output directory to keep result files.
-c VERIFY_CONDITION,          Directory path to the file containing the conditions.
-r VERIFY_OUTPUT,             Path to the verify_file result files.
-s SQLITE_D,                  sqlite database file captured by reprozip tool include dependency files.
-o PEDS_OUTPUT,               Json output file of peds script that contains process commands and file with error.
-m CAPTURE_MODE,              The script captures all temporary and multi-write files, when this flag is set as true.
-p CAP_CONDITION              Indicate specific pipeline execution to capture under which condition (e.g. first or second).
-d DESCRIPTOR                 Boutiques descriptor file of the first pipeline condition (e.g. Centos7).
-i INVOCATION                 Boutiques invocation file of the first pipeline condition (e.g. Centos7).
-d2 DESCRIPTOR_COND2          Boutiques descriptor file of the second pipeline condition (e.g. Centos6).
-i2 INVOCATION_COND2          Boutiques invocation file of the second pipeline condition (e.g. Centos6).
```

Figure shows the iteration of error recognition and the final graph produced by `auto-peds` script in a simple example.
![Alt text](./reprotools/test/peds_test_data/classification.png?raw=true "Title")
