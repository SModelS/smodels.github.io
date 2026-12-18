<p align="center"><img src="https://smodels.github.io/pics/banner.png" alt="banner"></p>

# A tool for interpreting simplified-model results from the LHC
Leo Constantin, Sabine Kraml, Andre Lessa, Arpita Mondal, Wolfgang Waltenberger

 <font color='grey'>Previously involved in SModelS: Ga&#235;l Alguero, Mohammad Mahdi Altakach, Federico Ambrogi, Jan Heisig, Charanjit K. Khosa, Juhi Dutta, Suchita Kulkarni, Ursula Laa, Veronika Magerl, Wolfgang Magerl, Sahana Narasimha, Philipp Neuhuber, Timoth&eacute;e Pascal, Doris Proschofsky, Camila Ramos, Humberto Reyes-Gonz&aacute;lez, Th&eacute;o Reymermier, Jory Sonneveld, Michael Traub, Yoxara Villamizar, Matthias Wolf, Alicia Wongel </font>

<nav align="left">
  <a href="https://smodels.readthedocs.io/en/latest/"><img src="pics/navigation/online-manual.svg" alt="Online manual" width="145" height="34"></a>
  <a href="https://smodels.readthedocs.io/en/latest/Installation.html"><img src="pics/navigation/installation.svg" alt="Installation" width="145" height="34"></a>
  <a href="https://smodels.github.io/docs/ListOfAnalyses"><img src="pics/navigation/list-of-analyses.svg" alt="List of analyses" width="145" height="34"></a>
  <a href="https://smodels.github.io/docs/Validation"><img src="pics/navigation/validation-plots.svg" alt="Validation plots" width="145" height="34"></a>
  <a href="https://smodels.github.io/docs/SmsDictionary"><img src="pics/navigation/sms-dictionary.svg" alt="SMS dictionary" width="145" height="34"></a>
  <a href="https://github.com/SModelS/smodels/issues"><img src="pics/navigation/q-and-a.svg" alt="Q &amp; A" width="145" height="34"></a>
 <a href="https://github.com/SModelS/smodels/blob/main/KnownIssues"><img src="pics/navigation/known-issues.svg" alt="Known issues" width="145" height="34"></a>
   <a href="https://github.com/SModelS/smodels"><img src="pics/navigation/source-code.svg" alt="Source code" width="145" height="34"></a>
  <a href="https://github.com/SModelS/smodels-database-release"><img src="pics/navigation/databases.svg" alt="Databases" width="145" height="34"></a>
  <a href="https://smodels.github.io/docs/CodeReleases"><img src="pics/navigation/releases.svg" alt="Releases" width="145" height="34"></a>
</nav>

<br><br>

[![GitHub Project](https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub)](https://github.com/SModelS)
[![PyPI version](https://badge.fury.io/py/smodels.svg)](https://badge.fury.io/py/smodels)
[![Anaconda version](https://anaconda.org/conda-forge/smodels/badges/version.svg)](https://anaconda.org/conda-forge/smodels/)
<!-- [![Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SModelS/tutorials/blob/main/index.ipynb) -->
[![CodeFactor](https://www.codefactor.io/repository/github/smodels/smodels/badge/main)](https://www.codefactor.io/repository/github/smodels/smodels/overview/main)
[![Docs](https://img.shields.io/badge/docs-main-blue.svg)](https://smodels.readthedocs.io)
[![OpenMAPP](pics/openmapp-badge.svg)](https://openmapp.gitlab.io/analysis-summary/)

------------------------------------------------------------------------

### 18 Dec 2026: [SModelS version 3.3.0](https://github.com/SModelS/smodels/releases) available ([what's new](https://smodels.readthedocs.io/en/latest/ReleaseUpdate.html))

**Changes in the code:**
  * Fixed a bug with prefit CLs and upper limit values for NNs
  * Fixed the Asimov data treatment for simplified likelihoods and analysis
    combinations, aligning their CLs and upper limits with the NN treatment.
    Asimov computers are now cached per evaluation type, nll\_minA is the
    Asimov nll at mu=0, and the a posteriori convention uses mu\_hat=0 and
    nll=nllA. Results for simplified-likelihood and analysis-combination
    CLs and upper limits may change slightly
  * Fixed database.getExpResults ( txnames = [ ... ] ) filter, it got ignored
    in recent SModelS versions
  * A "~" in database paths now expands to $HOME
  * NNAdapter now imported from hep\_olll (pypi)
  * Theory predictions for combined SRs now list only the txnames, topologies
    and signal cross-section entering the combination.
    This can lead to small changes in the output, but it does not impact
    the r-value

**Changes/additions to the database:**
  * Introduced model type "full\_pyhf" in statModels
  * NN models in existing analyses:
    - Updated NN models for ATLAS-SUSY-2019-09, ATLAS-SUSY-2019-08,
                            ATLAS-SUSY-2018-04, ATLAS-SUSY-2018-32
    - Changed to NN model with signal uncertainties for ATLAS-SUSY-2018-16
  * Database update: new UL-type and EM-type results for vector-like quark (VLQ) topologies
    (new txnames TBB\*, TTT\*, TXX\*, TYY\*) from recast in arXiv:2609.00127
    for ATLAS-SUSY-2016-07, ATLAS-SUSY-2016-14, ATLAS-SUSY-2018-09,
    ATLAS-SUSY-2018-10, ATLAS-SUSY-2018-22, ATLAS-SUSY-2018-31,
    CMS-SUS-16-033, CMS-SUS-19-006, CMS-EXO-19-002 and CMS-TOP-18-003
    (CMS-EXO-19-002 and CMS-TOP-18-003 are new analyses in v3.3.0)
    -  **NOTE:** for scenarios with VLQs, it is recommended to
    use the "nonaggregated" database add-on addition to "official"

**Changes that do not affect the end user:**
  * First experimental support for roofit via spey
  * Updated unit-test reference outputs for the revised Asimov treatment
  * Introduced convenience theoryprediction.experimentalId method
  * In case a text database is given, and we have an unpickling error,
    try repickling (only affecting running in parallel on clusters
    with text database)
  * Started modelMeta to document provenance of stats models
  * Increased verbosity in determineBrentBracket
  * Small fix in pyhfInterface.totalYieldsFromSignals debugging method
  * Renamed the pmSigma argument to nnSigma in the statistical interfaces.
    nnSigma explicitly denotes the uncertainty from the NN model only, not
    any other statistical or systematic uncertainty
  * Small build fix for resummino adapter if gsl is in non-standard path
  * mu=1e9 added to list of values tried out when bracketing upper limits
  * Phasing out getLlhds in favor of getNLLs
  * Fixed potential double counting of topologies for overlapping txnames
    in EM results

### 2 Sep 2026: [SModelS version 3.2.0](https://github.com/SModelS/smodels/releases) available ([what's new](https://smodels.readthedocs.io/en/latest/ReleaseUpdate.html))

* **First support for NN surrogate statistical models (ONNX format)**
* Modified the syntax for statistical models in the database: in the globalInfo.txt files, the fields datasetOrder, covariance, jsonFiles and jsonFiles\_FullLikelihood have been replaced by regionMappings, regionSets and statModels. Note that this **breaks backwards compatibility**
* Small fixes in likelihood calculations and pyhf interface
* Moved all interfaces from .likelihoods to .nlls
* Updated lheReader to properly deal with MG5 LHE files (fixes github issue [#53](https://github.com/SModelS/smodels/issues/53), see also discussion [#54](https://github.com/SModelS/smodels/issues/54))
* Fixed pythia8 paths in automatic downloader
* Introduced a printer registry for out-of-repo printers
* Database extension (stat models): added ONNX models to ATLAS-SUSY-2018-04, ATLAS-SUSY-2018-16, ATLAS-SUSY-2018-32, ATLAS-SUSY-2019-08, ATLAS-SUSY-2019-09 -- thanks to Humberto Reyes-Gonzalez, Joaquin Iturriza Ramirez and Rafal Maselek
* Database extension (new results): added ATLAS-SUSY-2018-09 (EM), ATLAS-SUSY-2019-04 (EM), ATLAS-SUSY-2020-27 (UL+EM), CMS-SUS-18-004 (EM), CMS-EXO-19-019 (UL), CMS-SUS-21-008 (UL), CMS-SUS-23-003 (UL) -- thanks to Lucas Heck and Axel Schwingrouber-Mazet for valuable contributions
* Database now pickles with protocol 5 instead of protocol 4

------------------------------------------------------------------------

## Documentation and further info

* A detailed documentation is available in the [online manual](https://smodels.readthedocs.io/en/latest/)
* For instructions on how to install SModelS, check the [installation section in the manual](https://smodels.readthedocs.io/en/latest/Installation.html).
* Here are the [list of analyses](docs/ListOfAnalyses) in the latest database version, the respective [validation plots](docs/Validation) and an [SMS dictionary](https://smodels.github.io/docs/SmsDictionary) explaining the Tx names used by SModelS.
* You may also want to check the [release notes](https://smodels.readthedocs.io/en/latest/ReleaseUpdate.html), the [database releases](https://github.com/SModelS/smodels-database-release/releases)
and [known issues](https://github.com/SModelS/smodels/blob/main/KnownIssues)
* A discussion of re-interpretation methods and tools, and recommendations about the presentation of results can be found in this [report](https://arxiv.org/abs/2003.07868) by the [LHC Reinterpretation Forum](https://twiki.cern.ch/twiki/bin/view/LHCPhysics/InterpretingLHCresults), [arXiv:2003.07868](https://arxiv.org/abs/2003.07868).
* A list of [publications referring to SModelS](https://inspirehep.net/literature?sort=mostrecent&size=25&page=1&q=refersto%3Arecid%3A1269436) from Inspire.
* SModelS is interfaced to [micrOMEGAs](https://micromegasdm.github.io) (see section 15.2 of the [micrOMEGAs manual](https://micromegasdm.github.io/v7.1/manual_7.1.pdf)) and to [NMSSMTools](https://www.lupm.in2p3.fr/users/nmssm/package.html). Note that the micrOMEGAs interface comes with its own cross section computation via Calchep.

### Issues

* For questions and comments, see the github issue tracker at <https://github.com/SModelS/smodels/issues>.

------------------------------------------------------------------------

### If you use SModelS, please cite the following papers:

* *SModelS v3: going beyond Z<sub>2</sub> topologies*, Mohammad M. Altakach, Sabine Kraml, Andre Lessa, Sahana Narasimha, Timothée Pascal, Camila Ramos, Yoxara Villamizar, Wolfgang Waltenberger, [arXiv:2409.12942](https://arxiv.org/abs/2409.12942) [JHEP 11 (2024) 074](https://doi.org/10.1007/JHEP11(2024)074)
* *SModelS v2.3: enabling global likelihood analyses*, Mohammad M. Altakach, Sabine Kraml, Andre Lessa, Sahana Narasimha, Timothée Pascal, Wolfgang Waltenberger, [arXiv:2306.17676](https://arxiv.org/abs/2306.17676), [SciPost Phys. 16 (2024) 101](https://doi.org/10.21468/SciPostPhys.16.4.101)
* *Constraining new physics with SModelS version 2*, Gael Alguero, Jan Heisig, Charanjit Khosa, Sabine Kraml, Suchita Kulkarni, Andre Lessa, Humberto Reyes-Gonzalez, Wolfgang Waltenberger, Alicia Wongel, [arXiv:2112.00769](https://arxiv.org/abs/2112.00769), [JHEP 08 (2022) 068](https://doi.org/10.1007/JHEP08(2022)068)
* *A SModelS interface for pyhf likelihoods*, Gael Alguero, Sabine Kraml, Wolfgang Waltenberger, [arXiv:2009.01809](https://arxiv.org/abs/2009.01809), [CPC March 2021, 107909](https://doi.org/10.1016/j.cpc.2021.107909)
* *SModelS v1.2: long-lived particles, combination of signal regions, and other novelties*, Federico Ambrogi et al., [arXiv:1811.10624](https://arxiv.org/abs/1811.10624), [CPC 251, June 2020, 106848](https://doi.org/10.1016/j.cpc.2019.07.013)
* *SModelS v1.1 user manual: improving simplified model constraints with efficiency maps*, Federico Ambrogi, Sabine Kraml, Suchita Kulkarni, Ursula Laa, Andre Lessa, Veronika Magerl, Jory Sonneveld, Michael Traub, Wolfgang Waltenberger [arXiv:1701.06586](http://arxiv.org/abs/1701.06586), [CPC 227 (2018) 72-98](https://www.sciencedirect.com/science/article/pii/S0010465518300353?via%3Dihub)
 * *SModelS: a tool for interpreting simplified-model results from the LHC and its application to supersymmetry*, Sabine Kraml, Suchita Kulkarni, Ursula Laa, Andre Lessa,  Wolfgang Magerl, Doris Proschofsky, Wolfgang Waltenberger, [arXiv:1312.4175](http://arxiv.org/abs/arXiv:1312.4175), [EPJC (2014) 74:2868](http://link.springer.com/article/10.1140/epjc/s10052-014-2868-5)

Moreover

* If you use the *cross section calculator* please cite [Pythia](https://pythia.org), [NLLfast](https://www.uni-muenster.de/Physik.TP/~akule_01/nnllfast/doku.php?id=nllfast), and [Resummino](https://resummino.hepforge.org/)
* If you use the Fastlim results in the database, please cite *Fastlim 1.0* [arXiv:1402.40492v1](http://arxiv.org/abs/1402.40492), [EPJC74 (2014) 11](https://link.springer.com/article/10.1140%2Fepjc%2Fs10052-014-3163-1).

For convenience a [references.bib](https://github.com/SModelS/smodels/blob/main/references.bib) file containing all relevant references is provided with the [code](https://github.com/SModelS/smodels/).
Likewise, a [database.bib](https://github.com/SModelS/smodels-database-release/blob/main/database.bib) file with references to all the ATLAS and CMS analyses used is provided in the [text database](https://github.com/SModelS/smodels-database-release/).

------------------------------------------------------------------------

## Working principle

SModelS is an automatic, public tool for interpreting simplified-model results
from the LHC. It is based on a general procedure to decompose Beyond the
Standard Model (BSM) collider signatures into Simplified Model Spectrum (SMS)
topologies. Our method provides a way to cast BSM predictions for the LHC in
a model independent framework, which can be directly confronted with the
relevant experimental constraints. The main SModelS ingredients are

  * the decomposition of the BSM spectrum into SMS topologies
  * a database of experimental SMS results
  * matching between the decomposition and results database, including the tools to perform various kinds of statistical inference

as illustrated in the scheme below.

<p align="center"><img src="https://smodels.github.io/pics/smodelsSchemeV3.png" width="640" height="500"></p>


### Release history
* For code and database releases, see [download](docs/CodeReleases)


<br><br>

<img src="logos/CCNH-logo.jpg" height="140pt" align="bottom"> &nbsp; &nbsp;
<img src="logos/mbi.png" height="160pt" align="bottom"> &nbsp; &nbsp;
<img src="logos/LPSC_Grenoble_Modane.jpg" height="140pt" align="bottom"> <br>
<!-- <img src="logos/rwth.png" height="80pt" align="middle"> &nbsp; -->
<!-- <img src="logos/hephy-logo.png" height="140pt" align="bottom"> &nbsp; &nbsp; -->
<!-- <img src="logos/unige.png" height="120pt" align="middle"> &nbsp; -->
<!-- <img src="logos/logo_UCLouvain.jpeg" width="280pt" align="middle"> -->
<!-- <img src="logos/glasgow.jpg" width="280pt" align="middle"> -->
