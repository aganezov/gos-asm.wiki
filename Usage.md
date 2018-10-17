**GOS-ASM** scaffolder during its installation adds the `gos-asm.py` executable script to the python environment `PATH`. 

### Execution

The `gos-asm.py` script expects a single parameter in a form of configuration file written in python language.

Example usage:
````bash
    gos-asm.py config.py
````

The configuration file contains all the information that the scaffolder requires to run. Example configuration files can be found in the GOS-ASM distribution in the [`examples`](https://github.com/aganezov/gos-asm/tree/master/gos_asm/examples) folder:

* [`config.py`](https://github.com/aganezov/gos-asm/blob/master/gos_asm/examples/n_repeats/chimp/2000/config.py) for the setup with no repeats information on several primate genomes, with a chimpanzee genome being targeted for the scaffolding
* [`config.py`](https://github.com/aganezov/gos-asm/blob/master/gos_asm/examples/w_repeats/chimp/2000/config.py) for the setup with repeats information on several primate genomes, with a chimpanzee genome being targeted for the scaffolding

### Configuration files structure
The configuration files are simple python files, and thus a full blown programming in them is possible.

We explore the example [`config.py`](https://github.com/aganezov/gos-asm/blob/master/gos_asm/examples/n_repeats/chimp/2000/config.py) file for the chimpanzee scaffolding example.

---
Creating a variable `exp_dir` using the python `os` module with a platform-independent value set to the directory of the configuration file.
````python
import os

exp_dir = os.path.dirname(__file__)
````

---
When GOS-ASM utilizes integration with `MGRA` we need to specify path to the `MGRA` executable.
By default we try to get the path to `MGRA` executable from the environment variable `MGRA_PATH`, if set. 
If not, the default value for `mgra_path` variable is set to `indel_mgra` value, which is the name of the binary, that the `MGRA` version for `GOS-ASM` produces. Plain `indel_mgra` value works only if the `indel_mgra` is in the current `PATH`.
````python
mgra_path = os.environ.get('MGRA_PATH', None)
if mgra_path is None:
    mgra_path = "indel_mgra"
````

--- 
GOS-ASM expects a top level `configuration` dict variable to be defined.

`experiment_name` - text name of the current experiments.
````python
configuration = {
    "experiment_name": "Chimp 2000 no repeats",
````
`experiment_info` - long multiline text description of the current experiment.
````python 
    "experiment_info": """
        6 genomes are taken as input: Chimpanzee, Mouse, Rat, Dog, Cat and Opossum.
        Chimpanzee genome is fragment with repeats of length >= 2000 bp.
        No flanking repeats are present in the input data.
        All duplicated genes are filtered out.
        (((chimpanzee,(mouse, rat)),(cat,dog)),opossum); is utilized for observed genome set.
    """,
````

a `gos-asm` key denotes a comprehensive dictionary, that described the elements of the current `gos-asm` run.

````python
    "gos-asm": {
````

`input` - a dictionary describing the input files used in the `gos-asm`. 

* `block_orders_file_paths` key in the `input` dictionary is a list with full paths to the grimm formatted datasets of (in)complete scaffold assemblies for the considered organisms (both targeted for scaffolding, and not).
* `phylogenetic_tree` key in the `input` dictionary is a newick string phylogenetic tree format for the set of considered organisms.
* `target_organisms` key in the `input` dictionary is the list of oganisms names which genomes will be targeted for the scaffolding.

````python
        "input": {
            "block_orders_file_paths": [
                os.path.join(exp_dir, "blocks.txt")
            ],
            "phylogenetic_tree": "(((chimpanzee,(mouse, rat)),(cat,dog)),opossum);",
            "target_organisms": ["chimpanzee"],

        },
````

the `output` is a dictionary containing all the data with regards to the output of the GOS-ASM run.

* `dir` key in the `output` dictionary is a full path to the output directory for the GOs-ASM run.
````python
        "output": {
            "dir": os.path.join(exp_dir, "output")
        }
    },
````

the `mgra` key in the main configuration dictionary  describes all things related to the `MGRA` integration:

* `executable_path` is a full path for the `mgra_indel` executable
````python
    "mgra": {
            "executable_path": mgra_path,
        },
````
`algorihm` described the pipeline for the current GOS-ASM run.
````python
    "algorithm": {
````
`executable_containers` is a list of names of custom executable containers. 
This is an advanced topic and for regular use of GOS-ASM this value can be left empty, as a lot of default executable containers are already defined and implemented.

````python
        "executable_containers": [
        ],
````

`pipeline` is a dictionary describing all things about the algorithm's pipeline.

* `entries_names` is an ordered list (i.e., order is important) of executable tasks that will be executed. 

   * `task_input` - reads all the input data into the the execution data manager
   * `tmc_wrapper_CCA_balanced` - a task that for every target multicolor (both individual and combined ones in the descending order) that executes the search for assembly point based on the algorithm description in the first GOS-ASM [paper](https://www.sciencedirect.com/science/article/pii/S1476927115000225).
   * `cyclic_wrapper_MGRA_CCA_balanced` - a task that for every target multicolor (both individual and combined ones in the descending order) that executes an MGRA integrated search similar to the one in `tcm_wrapper_CCA_balanced`
   * `tcm_wrapper_phylo` - a task for for every target multicolor (both individual and combined ones in the descending order) executes the phylogeny informed search for the assembly points based on the algorithm description in the second GOS-ASM [paper](https://link.springer.com/chapter/10.1007/978-3-319-38782-6_20)
   * `task_output` - a task that outputs found assembly points as well as (co)assembled genomes.

````python
        "pipeline": {
            "entries_names": ["task_input",                         # reading data
                              "tmc_wrapper_CCA_balanced",           #   ###
                              "cyclic_wrapper_MGRA_CCA_balanced",   #   Assembly points detection
                              "tmc_wrapper_phylo",                  #   ###
                              "task_output"]                        # outputting data
        }
    }
}
````