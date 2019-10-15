## Pipelines Error Detection Script (PEDS)

The aim of `PEDS` is clustering processes and creating a graph model representation of all the processes which introduce errors in the pipeline
based on a dependency-file and a difference-matrix-file created by reprozip tool and `veryfyFiles.py` respectively.

### Prerequisites:

Graphviz , Boutiques and Docker modules

### Running the script:

```
usage: peds sqlite_db diff_file [-i IGNORE] [-g GRAPH] [-o OUTPUT_FILE] [-c CAPTURE_MODE]

sqlite_db,                    sqlite database file captured by reprozip tool include dependency files.
diff_file,                    A json file computed differences between pipeline results.
-i IGNORE,                    List of process names to ignore during classification.
-g GRAPH,                     Graph name in a dot file format to save as output. Also output graph will be rendered in a png file format as well.
-o OUTPUT_FILE,               Output path directory to keep the result files.
-c CAPTURE_MODE,              The script captures all temporary and multi-write files, when this flag is set as true.
```
  Note: We can use the following command, in order to create other file formats (e.g. svg, png and etc.) for the graph representation from dot file.

  * `dot -Tpng Graphmodel.dot -o Figure.png`