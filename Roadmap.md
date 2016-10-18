# Version 2.0
RELEASED 11/3/15

[Version 2.0](https://github.com/ioos/compliance-checker/releases) of the compliance checker was released in November 2015.  This release included unicode support, a number of new output formats, and support for the checker plug-in concept. In addition to the major 2.0 release, an online version of the compliance checker was made available and has a project on github to support it: [ioos/compliance-checker-web](https://github.com/ioos/compliance-checker-web)   

# Version 2.1
RELEASED 2/29/16

[Version 2.1](https://github.com/ioos/compliance-checker/milestones/Version%202.1) supports Python 3.0, removes deprecated dependencies, and includes critical bug fixing, better unicode support, and better messages for the CF checks.

As part of this version documentation will also be updated.  

# Version 2.2
RELEASED 5/3/16

[Version 2.2](https://github.com/ioos/compliance-checker/milestones/Version%202.2) will address additional outstanding bugs, updates to the ACDD and CF checkers, and user requests for clarifications on corrective actions.  It will also include a checker for ACDD 1.3, while continuing to support ACDD 1.2 by using the plug-in concept.  Because the ACDD checker is is a core checker updates will be included in the compliance checker releases.  As described below, other plug-ins, in particular an NCEI checker will also be released in the near future.

As part of this version documentation will also be updated.  

#Version 2.3

[Version 2.3](https://github.com/ioos/compliance-checker/milestone/7) will:
* improve language for prescribing corrective actions
* add documentation and example files that are 100% compliant
* improve the standard name check 
* provide a mechanism for dynamically updating the list of valid standard names
* provide a restful interface for working with DAP URLs
* provide ability to check file compliance using the CDL

#Version 3.0
Version 3.0 will provide improved feature detection for the CF Checker.  The CF Checker will be refactored so that it checks each section of the CF conventions based on the detected feature. The feature detection code written for the [NCEI plugin](https://github.com/ioos/cc-plugin-ncei/blob/master/cc_plugin_ncei/util.py), which defined features by the combination and order of dimensions/coordinate variables in variables, will likely be leveraged in this refactor.  

# Compliance Checker Plug-Ins

## ACDD 1.3

RELEASED 5/3/16

Add ACDD 1.3 checker, while continuing to support ACDD 1.2 checker - accomplished by developing them as separate plug-ins

## NCEI 1.1

RELEASED 6/15/16 

Implement [NCEI checker](https://github.com/ioos/cc-plugin-ncei) using NCEI 1.1  templates. 


## NCEI 2.0 

Add NCEI checker for 2.0 templates checker

This will be released in two phases, the first will include all feature types except for Swath, the 2nd will add the Swath feature type (after the NCEI Gold Standard file for Swath has been released).  

## UGrid

Need more info about current status of UGRID templates before proceeding

## COMT

Potentially write checker to support COMT modeling groups submission of data to COMT TDS.  