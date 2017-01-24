Welcome to the VMS_Basic-Extension-Description-Page wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users ''VMS_Basic Extension'' by IT professionals experienced in operating CAST AIP platform for Application analysis.

***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

# 1. Description
The Extension should be used in the following situations:
AI Admins who need to analyze applications which use VMS Basic.
If your application contains VMS Basic and you want to view these object types and their links with other objects, then you should install this extension.

## 1.1 Version
The table below indicates the current version of the Extension and history of versions.

* Version: 1.0.0
* Date: December 2016
* Key notes: Base Version
 
## 1.2 Use Cases
The Extension is covering the following use cases:
the following use cases:
 
* Technology: VMS BASIC
* Techno type: VMS BASIC
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: Yes

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented:

|CAST AIP Release   | Has previously worked |  In version of Extension |
| ------------- | ----------------- |  ------------------ | 
| 7.3.7   | Yes   | Current version (v1.0.0)   |

## 2.2 Other Technology Compatibility
The Extension has been implemented in the following context:
* If your application contains VMS Basic and you want to view these object types and their links with other objects
* The Quality model will work only in cast 7.3.7 version

## 2.3 Recent Implementation
| Date   | CAST version   | Extension version  | Key notes   |
| ------------- | ----------------- |  ------------------ | ------------------ |
| December 2016   | 7.3.7   | v1.0.0   | Current version   |

# 3. Prerequisites and Installation

# 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension: 
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
* If your application contains VMS Basic and you want to view these object types and their links with other objects
* The Quality model will work only in cast 7.3.7 version
* Deployment of quality model is a manual activity

## 4.2 Analysis Strategy
* Preprocess the BAS files
* Deploy the quality model
* Analyze the files using UA job

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

### Packaging and delivering source code of specific technology
The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:

| Source code type   | Required extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | ---------------   |
| BAS file   | *.bas   | Mandatory   |     |

### Pre-processors for UAs/UIs
Pre-processing : following steps are required to pre-process the source code for a correct analysis:
* Go To PREPROCESSOR folder
* Open ADD_START_END.exe.config file
* Set the parameters
  * PATH: input the path of source code
* Double click on ADD_START_END.exe,
* bas files will be pre-processed

### Analyzing source code of specific technology
To Deploy the Quality model follow these steps:
* Go To Rulesfolder
* Open Load_All.bat file
* Set the parameters
  * HOST:
  * DBNAME
  * PGPASSWORD
  * PORT
  * PSQLPATH
* Run the bat file

Import the assessment model "AssesmentModel_7.3.7_VMSBasic.pmx" present in the VMS Basic Extension root directory. Create the UA JOB and run the analysis.

## 4.4 Documentation History
No Additional information is available.

# 5. What results can be expected
Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten, the list of Quality rules that can be added.

## 5.1 Outputs
Once the analysis/snapshot generation has completed with the preprocessed code, the following objects, links will be available in CAST Enlighten/TCC.

## 5.2 Objects
* VMS Program
* VMS BASIC Sub Function
* VMS BASIC Sub Routine
* VMS BASIC Record

This translates to the following in CAST Enlighten:

## 5.3 Links
No additional information is available

## 5.4 Quality Rules
* Avoid undocumented Programs
* Avoid Programs with low comment/code ratio’s
* Avoid Program with No Header comments
* Avoid GOTO (should be GOSUB)
* Avoid ON ERROR (should be WHEN ERROR)
* Avoid program with High Cyclomatic complexity
* Avoid Program with no INITIALIZATION paragraph
* Avoid Program with no WRAP_UP paragraph
* Ensure all Files opened are actually closed
* Avoid missing fixed statements in Header code
* Phone Numbers should not be hard coded
* Social Security Numbers should not be hard coded
* Email ids should not be hard coded

# 6. Known Limitations

## 6.1 Limitations
Quality model can be used only for cast 7.3.7 version.

## 6.2 Possible Evolutions
No planned activities

# 7. Components Present in the Package
The following list indicates all the elements/components of the technical package.
* VMS_BASICMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* VMS_BASICLanguagePattern.xml: This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.