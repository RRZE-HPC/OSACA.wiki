# Installation
On most systems with python pip and setuputils installed, just run:

```bash
pip install --user osaca
```

To build OSACA from source, clone this repository using ``git clone https://github.com/RRZE-HPC/OSACA`` and run in the root directory:

```bash
python ./setup.py install
```

After installation, OSACA can be started with the command ``osaca`` in the CLI.

# Dependencies:
Besides the requirements installed with OSACA using pip, additional requirements for all functionalities of OSACA are:
-  [Python3](https://www.python.org/) >= 3.5
-  [Graphviz](https://www.graphviz.org/) (for dependency graph creation (minimal dependency is `libgraphviz-dev` on Ubuntu)
-  [Kerncraft](https://github.com/RRZE-HPC/kerncraft) >=v0.8.4 for marker insertion
-  [ibench](https://github.com/RRZE-HPC/ibench) or [asmbench](https://github.com/RRZE-HPC/asmbench/) for throughput/latency measurements