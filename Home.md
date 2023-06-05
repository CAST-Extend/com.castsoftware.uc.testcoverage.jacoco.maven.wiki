Welcome to the com.castsoftware.uc.testcoverage.jacoco.maven wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a set of Environment Profiles to replicate the behavior of standard Java Env Profiles when source code moved to Jakarta EE libraries. 

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses Jakarta EE 9.0+ libraries.   

How can one notice such a configuration is required ?

   

List of supported Jakarta packages for the last release :    

| Jakarta package          | content                                                     | promoted in AIP or JEE Analyzer since V. |
| -------------------------|:--------------------------------------------------------------------------- |:------------------------ |
| jakarta.persistence      | Set of 22 parametrization rules, from `Hibernate 4.3-5.1 JPA 2.1` Env. Profile | not yet               |


Upside - not yet implemented   
| Jakarta package          | content                                                     | promoted in AIP or JEE Analyzer since V. |
| -------------------------|:--------------------------------------------------------------------------- |:------------------------ |
| jakarta.ejb              | Set of X parametrization rules, from `EJB 3.1+` Env. Profile                | not yet                  |
| javax.enterprise.inject  | Set of X parametrization rules, from `JEE 7.0` Env. Profile                 | not yet                  |
| javax.servlet            | Set of X parametrization rules, from `JEE 7.0` Env. Profile                 | not yet                  |
| javax.faces              | Set of X parametrization rules, from `JSF 2.2` Env. Profile                 | not yet                  |
| javax.inject             | Set of X parametrization rules, from `Spring Framework 4.x` Env. Profile    | not yet                  |

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3.0| CSS 4.0| PG on Linux |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

With CMS, use Extension Downloeader, and then Server Manager / Manage extension to choose extension DDDD is loaded / attached to the triplet.   
With Console, just search for the extension and click `Install` link. (see below screen-shot).  
Console will prompt you to re-run an analysis.  

![Include extension in Console](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.jakarta.ee/main/Console_INCLUDE.png)

The extension is installed and the installation log, namely update_extensions.txt, reads :   
               com.castsoftware.labs.jakarta.ee.1.0.0
               INF: 2023-02-10 08:57:01: Downloading extension 'com.castsoftware.labs.jakarta.ee.1.0.0'
               Installing com.castsoftware.labs.jakarta.ee at version 1.0.0 to folder C:\ProgramData\CAST\CAST\Extensions.
               INF: 2023-02-10 08:57:02: Extension 'com.castsoftware.labs.jakarta.ee.1.0.0' is downloaded successfully
This ensure the extension is installed and wll be taken into account for your Jakarta EE application analysis.   

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as usual.


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     

parametization rules don't produce any log (too many hit).    


<a name="expect"></a>
# What results can you expect?

Client/Server links corresponding to the methods parametrized will be created towards the DB objects (created by SQL Analzer) if they exist.     

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- annotations are not part of this extension       


## Release Notes

## Version 1.0.0 Release Notes
* Initial publication, after installation tests     

## Version 1.1.0 Release Notes
* future release, based on feedback of previous ones
