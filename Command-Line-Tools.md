The following command-line tools are provided:

* [[dicomdump]] displays all of the attributes of a DICOM file
* [[dicomfind]] searches a directory for DICOM files, similar to UNIX "find"
* [[dicompull]] and copy files that match a query to a new directory
* [[dicomtocsv]] finds DICOM files and prints requested fields into a .csv file
* [[dicomtonifti]] converts DICOM files to NIfTI format
* [[niftitodicom]] converts NIfTI files to DICOM

## Query options

The tools dicomfind, dicompull, dicomtocsv, and dicomdump support the use of queries via the "-k" and "-q" options.  These options provide a unified syntax for supplying attributes to be used in a query.  The following two calls to dicomfind are equivalent, given the following contents of "query.txt":

    dicomfind . -k Modality=MR -k ImageType=ORIGINAL
    dicomfind . -q query.txt

Contents of "query.txt":

    # query.txt
    Modality=MR
    ImageType=ORIGINAL

The "-k" and "-q" options can be mixed on the same command line, since the query file is interpreted as a series of "-k" arguments.

Queries are always combined with a logical "and" operation, so the above query will only match files where Modality=MR and ImageType=ORIGINAL.

### Syntax

The general syntax for a query attribute is "Key=Value", though the "=Value" is optional.  If no value is given, then the attribute is simply used as a hint that programs like dicomtocsv should return information about the attribute.  Some examples of query syntax are as follows:

    SeriesDescription="*T1*"    # value in quotes, with wildcards (quotes are optional)
    SeriesDate=2011-2014        # date range (ranges are inclusive)
    PatientName="Smith^John"    # name (for names, matching is case-insensitive)
    PatientName                 # universal match (always matches)
    PatientName=                # ditto
    0008,0060=MR                # hexadecimal tag

The key must be the "Keyword" given in Part 6, Table 6-1 of the DICOM standard, or given in hexadecimal.  Double-quotes around the value are optional, unless the value contains spaces, in which case the quotes are mandatory.  A quote can be escaped by using two quote characters:

    SeriesDescription="DTI ""31"""  # DTI "31"

The backslash is not used as an escape character, because it is used in DICOM as a value separator:

    ImageType=ORIGINAL\PRIMARY      # two values: ORIGINAL and PRIMARY

As indicated by all these samples, "#" can be used to begin a comment, but it must be preceded by a space unless it appears at the beginning of the line.

