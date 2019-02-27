JSMS (the JSON MS/MS file format) is a proposed <a href="http://jsonlines.org/">JSON Lines</a> format alternative to the commonly used MGF file format to exchange MS/MS information in proteomics. JSMS uses the widely supported <a href="https://www.json.org/">Java Script Object Notation</a> to simplify parsing of the MS/MS information. It also provides for straightforward extensions of the file format without requiring changes in parsers that are only interested in the data.

==Introduction==

The MGF file format ([http://www.matrixscience.com/help/data_file_help.html Mascot Generic Format]) was introduced by Matrix Science Inc. in the 1990's are an alternative to the then widely-used DTA format. DTA files each contain data from a single LC-MS/MS scan, so an MS/MS run would result in many DTA files. MGF allowed for the inclusion of any number of scans into a single file, making it a simpler alternative for sending all of the data from an LC-MS/MS run across a network for analysis. Both DTA and MGF file formats resulted in simple, structured text ASCII files that could be easily read using a text editor.

An example of a simple MGF file for a single MS/MS spectrum is shown here:

<pre>BEGIN IONS
PEPMASS=413.2661
CHARGE=1+
TITLE=MS/MS scan
189.48956 1.9
283.62076 3.4
301.22977 66.3
311.08008 1.3
399.99106 2.3
END IONS</pre>

The simplicity of this format has led to its widespread use in proteomics informatics projects.

==Purpose==

The purpose of JSMS is to modernize this format and introduce the benefits of using [https://dzone.com/articles/why-you-cloud-be-using-json-vs-xml JSON] for simplified parser and generator development. Extending the language is a simple matter of either adding application-specific objects or additional keys to the three types of JSMS-specific objects, taking care not to redefine or reuse the language's reserved key names.

<u>JSMS is</u>:

#UTF-8 compatible, by definition. There are no problems associated with using non-ASCII characters, which can be useful when recording scientific symbols or non-English information.
#Easily extensible. Additional lines of JSON objects can be used to record application-specific information and additional keys can be added to each spectrum object, ''i.e.'', spectrum-specific data handling directives.
#Easy to validate on-the-fly. JSMS files are required to contain a hash value that can be used to determine if the file has been correctly transmitted across a network, prior to use.
#Easy to parse. Most programming languages provide simple mechanisms to unpack the data in a JSON object: no file-specific code is required.

<u>JSMS is NOT</u>:

#A replacement for existing XML file formats. mzXML and mzML are both commonly used to archive the MS/MS information from vendor-specific raw data files. Files in these formats serve as a source of information for the creation of a JSMS file.
#An archival file format. JSMS is for rapid, simple-to-use data exchange between software APIs.

==Design==

A JSMS example that records the information present in the MGF presented above is shown below. It contains the three types of objects defined in JSMS:
1. object containing the key "format" (one per file);
2. object containing the key "lv" (spectrum information, any number allowed);
3. object containing the key "validation" (file validation information, one per file).

<pre>{"format": "jsms 1.0", "source": "test.mgf", "created": "2019-02-24 13:16:33.306856"}
{"lv": 2, "pm": 413.2661, "pz": 1, "ti": "MS/MS scan", "sc": 1, "np": 5, "ms": [189.48956, 283.62076, 301.22977, 311.08008, 399.99106], "is": [1.9, 3.4, 66.3, 1.3, 2.3]}
{"validation": "sha256", "value": "42c2b93928c7d4306aa2f4fc6c817efcdb3cbdc4b308b73985bbf28a9cf7604f"} </pre>

Each line is a separate JSON object, which can be parsed without reference to the other lines. This feature of JSON Lines is important practically, because MS/MS data can be composed of millions of individual spectra. Such large objects can cause problems with some JSON parsers and the resulting data objects can be cumbersome.

The order of objects/lines in a file has no meaning. Any ordering information must be contained within the objects.

The '''type''' column values in the tables below have the following meanings:

1. string - a quote-delimited text string (<i>e.g.</i>, "MS/MS scan");
2. float - a floating point number represented in text (_e.g._, 123.12);
3. [float] - an array of floating point numbers; and
4. [string] - an array of quote-delimited text strings.

In the following tables, a key can either be required (R) or optional (O). Both types of keys are reserved for use by JSMS only: extensions to the language may not use those keys for any purpose.

==="format" object===

Only a single key:value pair is required for this type of object. Only one "format" object can be present in a file. 

<table cellpadding="3" cellspacing="3>
<tr>
<td>key name</td>
<td>type</td>
<td>R/O</td>
<td>value</td>
<td>description</td>
</tr>
<tr>
<td>"format"</td>
<td>string</td>
<td>R</td>
<td>"jsms v 1.0"</td>
<td>identifies the version of JSMS used for the file</td>
</tr>
</table>

==="lv" object===

This type of object contains the MS/MS data equivalent to an MGF spectrum: the information between the BEGIN IONS and END IONS lines. Any number of these objects may be present in a valid JSMS file.

{| class="wikitable" style="margin: auto;"
|-
! style="height:14px; width:100px; text-align:center;" | key name
! style="height:14px; width:60px; text-align:center;" | type
! style="height:14px; width:40px; text-align:center;" | R/O
! style="height:14px; width:100px; text-align:center;" | value
! style="height:14px; width:400px; text-align:left;" | description
|-
| style="height:14px; width:100px; text-align:center;" | "lv"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | MS/MS level
| style="height:14px; width:400px; text-align:left;" | MS/MS data = 2, MS/MS/MS = 3, MS/MS/MS/MS = 4, ''etc.''
|-
| style="height:14px; width:100px; text-align:center;" | "pm"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | PEPMASS
| style="height:14px; width:400px; text-align:left;" | parent ion m/z
|-
| style="height:14px; width:100px; text-align:center;" | "pz"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | CHARGE
| style="height:14px; width:400px; text-align:left;" | parent ion z
|-
| style="height:14px; width:100px; text-align:center;" | "pi"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | intensity
| style="height:14px; width:400px; text-align:left;" | parent ion intensity for quantitation
|-
| style="height:14px; width:100px; text-align:center;" | "qs"
| style="height:14px; width:60px; text-align:center;" | [float]
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | intensity
| style="height:14px; width:400px; text-align:left;" | array of quantitation values
|-
| style="height:14px; width:100px; text-align:center;" | "ti"
| style="height:14px; width:60px; text-align:center;" | string
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | TITLE
| style="height:14px; width:400px; text-align:left;" | description of spectrum
|-
| style="height:14px; width:100px; text-align:center;" | "sc"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | scan number
| style="height:14px; width:400px; text-align:left;" | the instrument's scan number for the spectrum
|-
| style="height:14px; width:100px; text-align:center;" | "rt"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | seconds
| style="height:14px; width:400px; text-align:left;" | a chromatographic retention time
|-
| style="height:14px; width:100px; text-align:center;" | "np"
| style="height:14px; width:60px; text-align:center;" | float
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | array dimension
| style="height:14px; width:400px; text-align:left;" | the length of the "ms", "is" and "zs" arrays
|-
| style="height:14px; width:100px; text-align:center;" | "ms"
| style="height:14px; width:60px; text-align:center;" | [float]
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | m/z
| style="height:14px; width:400px; text-align:left;" | array of measured fragment ion m/z values
|-
| style="height:14px; width:100px; text-align:center;" | "is"
| style="height:14px; width:60px; text-align:center;" | [float]
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | intensity
| style="height:14px; width:400px; text-align:left;" | array of measured fragment ion intensity
|-
| style="height:14px; width:100px; text-align:center;" | "zs"
| style="height:14px; width:60px; text-align:center;" | [float]
| style="height:14px; width:40px; text-align:center;" | O
| style="height:14px; width:100px; text-align:center;" | charge
| style="height:14px; width:400px; text-align:left;" | array of measured fragment ion charges
|}

==="validation" object===

This type of object contains overall file validation information. Only one of these objects may be present in a valid JSMS file.

{| class="wikitable" style="margin: auto;"
|-
! style="height:14px; width:100px; text-align:center;" | key name
! style="height:14px; width:60px; text-align:center;" | type
! style="height:14px; width:40px; text-align:center;" | R/O
! style="height:14px; width:100px; text-align:center;" | value
! style="height:14px; width:400px; text-align:left;" | description
|-
| style="height:14px; width:100px; text-align:center;" | "validation"
| style="height:14px; width:60px; text-align:center;" | string
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | hash type
| style="height:14px; width:400px; text-align:left;" | currently only SHA-256
|-
| style="height:14px; width:100px; text-align:center;" | "value"
| style="height:14px; width:60px; text-align:center;" | string
| style="height:14px; width:40px; text-align:center;" | R
| style="height:14px; width:100px; text-align:center;" | hash
| style="height:14px; width:400px; text-align:left;" | hexadecimal representation of the file's hash
|}

The hash value for a file is calculated as follows:

# the object containing the "validation" key is removed;
# all whitespace between objects is removed; and
# the SHA-256 hash value is calculated for the entire remaining string.

===Extensions===

Any number of other objects can be added to a JSMS file, so long as they conform to the JSON Lines idea (one line per complete JSON object) and they do not use the keys used by JSMS. These new objects must be included in the hash value calculation.

Any number of additional key/value pairs may be added to any of the JSMS objects described above, so long as the final objects result a in valid JSON Lines format.

==Demonstration code==

An FTP site containing examples demonstrating how to create and validate JSMS files is located at [ftp://ftp.thegpm.org/projects/jsms ftp://ftp.thegpm.org/projects/jsms]. This folder contains software and demo files for the JSMS project. Small files are also host on [https://github.com/RonBeavis/JSMS GitHub]. All of the Python files (.py) are written in Python 3.

Copyright © 2019 Ronald C. Beavis
Licensed under Apache License, Version 2.0, January 2004
Project information at https://wiki.thegpm.org/wiki/Jsms

This folder contains software and demo files for the JSMS project. All of the Python files (.py)
are written in Python 3.

jsms_from_mgf.py - creates a JSMS formatted file from an MGF formatted file
:	To use, type: 
	
:	<code>>python jsms_from_mgf.py MGF_FILE_NAME JSMS_FILE_NAME</code>
	
:	If the JSMS_FILE_NAME ends with ".gz", a gzip compressed file will be output, otherwise a plain text file

jsms_from_mzml.py - creates a JSMS formatted file from an mzML formatted file
:	To use, type: 
	
:	<code>>python jsms_from_mgf.py MZML_FILE_NAME JSMS_FILE_NAME</code>
	
:	If the JSMS_FILE_NAME ends with ".gz", a gzip compressed file will be output, otherwise a plain text file
	
jsms_validator.py - validates an existing JSMS formatted file
:	To use, type:

:	<code>>python jsms_validator.py JSMS_FILE_NAME</code>

:	If the JSMS_FILE_NAME ends with ".gz", the file will be read as a gzip compressed file

jsms_min_parser.py - parses an existing JSMS formatted file
:	To use, type:

:	<code>>python jsms_min_parser.py JSMS_FILE_NAME</code>

:	Reads a JSMS file into objects and lists the parent ion m/z values from the file

little_test.mgf - a one spectrum MGF file for testing<br />
msconvert_test.mgf - a multiple spectra MGF file for testing<br />
msconvert_test.mzml - a multiple spectra mzML file for testing

little_test.mgf.jsms - little_test.mgf converted to JSMS using jsms_from_mgf.py<br />
msconvert_test.mgf.jsms - msconvert_test.mgf converted to JSMS using jsms_from_mgf.py<br />
msconvert_test.mzml.jsms - msconvert_test.mgf converted to JSMS using jsms_from_mzml.py

==Participation and contact information==

If you are interested in helping with the development and use of JSMS, please contact the project coordinator [mailto:rbeavis@beavisinformatics.ca Ron Beavis].

==Date and Revision Level==

This document was last revised on 2019-02-27T16:12:00Z.

The current JSMS version is "jsms 1.0".

