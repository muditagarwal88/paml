# Phylogenetic Analysis by Maximum Likelihood

## What's different in this fork




**PAML** (for **Phylogenetic Analysis by Maximum Likelihood**) is a package of programs for phylogenetic analyses of DNA or protein sequences using maximum likelihood. It is maintained by [**Ziheng Yang**](http://abacus.gene.ucl.ac.uk/) and distributed under the GNU GPL v3.

Before running any of the programs included in the `PAML` software, please go through the different sections of this Wiki, where a detailed explanation of how to install and run the programs is given. One of the main problems users face is related to **data formatting**. In that way, please make sure that you go through the **section [`Data formatting` in the PAML Wiki](https://github.com/abacus-gene/paml/wiki/Data-formatting)** before running any `PAML` program and format your input data files and control files accordingly.

## Quick Start

This example runs a simple analysis using `codeml` on a dataset of primate lysozyme genes. It's a good way to check if PAML is compiled and running correctly on your system.

1.  **Get the source code:**

    ```bash
    git clone https://github.com/abacus-gene/paml.git
    cd paml
    ```

2.  **Compile the programs:**

    Navigate to the `src` directory and run `make`.

    ```bash
    cd src
    make -f Makefile
    ```
    This will create the executables (like `codeml`, `baseml`, etc.) in the `paml/bin` directory.

3.  **Run an example analysis:**

    Now, let's run `codeml` with an example dataset.

    ```bash
    cd ../examples/lysozyme
    ../../bin/codeml codeml.ctl
    ```

4.  **Check the output:**

    The program will print a lot of information to the screen and generate an output file, typically named `rst` or `mlc`. If the run completes without errors, you're all set! You can compare your output file with the `rst.M0` file in the same directory to see if they match.

    For more detailed tutorials and explanations of the different programs and control files, please see the [Documentation](#documentation) section below.

> [!IMPORTANT]
>
> * Problems with input data, control files, error/warning messages output by the `PAML` programs (which inform users about formatting issues in their input files or wrong settings in their control files), and general questions should be posted in the **[`PAML` discussion group](https://groups.google.com/g/pamlsoftware?pli=1)**. **Before posting a message, please [use the search tool in the `PAML` discussion group](https://groups.google.com/g/pamlsoftware) to check whether your question/s have already been asked by other `PAML` users. You should also refer to [the FAQs document](https://github.com/abacus-gene/paml/blob/master/doc/pamlFAQs.pdf)**. If you still cannot find an answer to your question/s, please post them in the [**`PAML` discussion group**](https://groups.google.com/g/pamlsoftware).
> * Please, **do not** paste the screen output and the error/warning that you get without any reference when you are requesting help. Instead, make sure that you attach the input data and the control files you are using, explain how you ran `PAML`, which `PAML` version you are using, etc. In that way, your issue will be **much easier and faster to troubleshoot**. You can find more information about **how to report your warning/error message [on this website](https://uxwritinghub.com/error-message-examples/)**.
> * **Please, only raise an issue on this GitHub repository when you experience technical problems such as compiling issues, programs aborting or not running at all, etc.**

## Installation

ANSI C source codes and executable files are distributed for UNIX, Linux, and Mac OS X (see the [latest stable release available on this GitHub repository](https://github.com/abacus-gene/paml/releases)). `PAML` is not good for tree making, although it may be used to estimate parameters and test hypotheses to study the evolutionary process once you have reconstructed trees using other programs such as [`RAxML-NG`](https://github.com/amkozlov/raxml-ng), [`IQ-TREE`](http://www.iqtree.org/), [`PAUP*`](https://paup.phylosolutions.com/), [`PHYLIP`](https://evolution.genetics.washington.edu/phylip/doc/main.html), [`PhyML`](http://www.atgc-montpellier.fr/phyml/), etc.

To download and install `PAML` software, please follow the next links in the wiki:

* [Downloading and installing `PAML`](https://github.com/abacus-gene/paml/wiki/Installation)
  * [`PAML` for Linux](https://github.com/abacus-gene/paml/wiki/Installation#paml-for-linux)
    * [How to export paths in Linux](https://github.com/abacus-gene/paml/wiki/Installation#exporting-paths-linux)
  * [`PAML` for Mac OS X](https://github.com/abacus-gene/paml/wiki/Installation#paml-for-mac-os-x)
    * [How to export paths in Mac OS X](https://github.com/abacus-gene/paml/wiki/Installation#exporting-paths-mac-os-x)
  * [`PAML` for Windows 10 or later](https://github.com/abacus-gene/paml/wiki/Installation#paml-for-windows-10-or-later)
    * [How to export paths using the Windows Subsystem for Linux](https://github.com/abacus-gene/paml/wiki/Installation#exporting-paths-wsl)
  * [Old compiled versions of `PAML`](https://github.com/abacus-gene/paml/wiki/Installation#old-compiled-versions-of-paml)
    * [`PAML` for Mac OS X](https://github.com/abacus-gene/paml/wiki/Installation#old-paml-versions-for-mac-os-x)
    * [`PAML` for Windows 9x/NT/2000/XP/Vista 7](https://github.com/abacus-gene/paml/wiki/Installation#old-paml-versions-for-windows-9xnt2000xpvista-7)
  * [Graphical user interface: PAML-X](https://github.com/abacus-gene/paml/wiki/Installation#graphical-user-interface-paml-x)

## Documentation

The [PAML Wiki](https://github.com/abacus-gene/paml/wiki/) is still under construction :wrench: -- we are slowly migrating the [PAML documentation in PDF format](https://github.com/abacus-gene/paml/blob/master/doc/pamlDOC.pdf) to a more interactive and engaging tutorial!

In the meantime, you can access the following sections, which are also detailed in the PAML Wiki home section:

* [Overview](https://github.com/abacus-gene/paml/wiki/Overview)
  * [`PAML` documentation](https://github.com/abacus-gene/paml/wiki/Overview#paml-documentation)
  * [What `PAML` programs can do](https://github.com/abacus-gene/paml/wiki/Overview#what-paml-programs-can-do)
  * [What `PAML` programs cannot do](https://github.com/abacus-gene/paml/wiki/Overview#what-paml-programs-cannot-do)
* [Data formatting](https://github.com/abacus-gene/paml/wiki/Data-formatting)
  * [Sequence data file format](https://github.com/abacus-gene/paml/wiki/Data-formatting#sequence-data-file-format)
    * [Sequential and interleaved formats](https://github.com/abacus-gene/paml/wiki/Data-formatting#sequential-and-interleaved-formats)
      * [Species/sequence names](https://github.com/abacus-gene/paml/wiki/Data-formatting#speciessequence-names)
      * [Option `G`](https://github.com/abacus-gene/paml/wiki/Data-formatting#option-g)
      * [Option `G` for codon sequences (`codeml` with `seqtype = 1`)](https://github.com/abacus-gene/paml/wiki/Data-formatting#option-g-for-codon-sequences-codeml-with-seqtype--1)
    * [Site pattern counts](https://github.com/abacus-gene/paml/wiki/Data-formatting#site-pattern-counts)
  * [Tree file format and representations of tree topology](https://github.com/abacus-gene/paml/wiki/Data-formatting#tree-file-format-and-representations-of-tree-topology)
    * [Parenthesis notation](https://github.com/abacus-gene/paml/wiki/Data-formatting#parenthesis-notation)
    * [Tree files produced by `PAUP` and `MacClade`](https://github.com/abacus-gene/paml/wiki/Data-formatting#tree-files-produced-by-paup-and-macclade)
    * [Branch or node labels](https://github.com/abacus-gene/paml/wiki/Data-formatting#branch-or-node-labels)
    * [Divergence date symbol `@`](https://github.com/abacus-gene/paml/wiki/Data-formatting#divergence-date-symbol-)
    * [Branch representation of tree topology](https://github.com/abacus-gene/paml/wiki/Data-formatting#branch-representation-of-tree-topology)
* [Substitution models](https://github.com/abacus-gene/paml/wiki/Substitution-models)
  * [Nucleotide substitution models](https://github.com/abacus-gene/paml/wiki/Substitution-models#nucleotide-substitution-models)
  * [Codon substitution models](https://github.com/abacus-gene/paml/wiki/Substitution-models#codon-substitution-models)
    * [Branch models](https://github.com/abacus-gene/paml/wiki/Substitution-models#branch-models)
    * [Site models](https://github.com/abacus-gene/paml/wiki/Substitution-models#site-models)
      * [Suzuki and Gojobori’s (1999) method for detecting sites under positive selection](https://github.com/abacus-gene/paml/wiki/Substitution-models#suzuki-and-gojoboris-1999-method-for-detecting-sites-under-positive-selection)
    * [Branch-site models](https://github.com/abacus-gene/paml/wiki/Substitution-models#branch-site-models)
    * [Clade models](https://github.com/abacus-gene/paml/wiki/Substitution-models#clade-models)
    * [Mutation-selection models](https://github.com/abacus-gene/paml/wiki/Substitution-models#mutation-selection-model)
  * [Amino acid substitution models](https://github.com/abacus-gene/paml/wiki/Substitution-models#amino-acid-substitution-models)
* **`PAML` programs**
  * [BASEML](https://github.com/abacus-gene/paml/wiki/BASEML)
  * [BASEMLG](https://github.com/abacus-gene/paml/wiki/BASEMLG)
  * [CODEML](https://github.com/abacus-gene/paml/wiki/CODEML)
  * [Evolver](https://github.com/abacus-gene/paml/wiki/Evolver)
  * [Infinitesites](https://github.com/abacus-gene/paml/wiki/Infinitesites)
  * [MCMCtree](https://github.com/abacus-gene/paml/wiki/MCMCtree)
  * [yn00](https://github.com/abacus-gene/paml/wiki/yn00)

## Citing `PAML`

**If you use `PAML`**, please cite the following:

* [Yang, Z (1997). PAML: a program package for phylogenetic analysis by maximum likelihood. *Comput. Appl. Biosci.* 13, 555-556](http://abacus.gene.ucl.ac.uk/ziheng/pdf/1997YangCABIOSv13p555.pdf).
* [Yang, Z (2007). PAML 4: Phylogenetic Analysis by Maximum Likelihood. *Mol. Biol. Evol.* 24, 1586-1591](https://academic.oup.com/mbe/article-pdf/24/8/1586/3853532/msm088.pdf).

### In addition...

**If you use the `PAML` program `MCMCtree`**, please cite the following papers if you have used