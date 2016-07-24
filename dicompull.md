Copy DICOM files from a CD or a DICOM directory and write them to a new directory structure.

## Usage

    dicompull [options] <directory> ...

## Options

    -L              Follow symbolic links (default).
    -P              Do not follow symbolic links.
    -k tag=value    Provide an attribute to be queried and matched.
    -q <query.txt>  Provide a file to describe the find query.
    -u <uids.txt>   Provide a file that contains a list of UIDs.
    -o <directory>  Directory to place the files into.
    -maxdepth n     Set the maximum directory depth.
    -name pattern   Set a pattern to match (with "*" or "?").
    -image          Restrict the search to files with PixelData.
    -series         Find all files in series if even one file matches.
    --silent        Do not report any progress information.
    --help          Print a brief help message.
    --version       Print the software version.

## Description

Find DICOM files in one directory and copy them into a new directory structure.  This is typically done to organize a set of DICOM files that were previously disorganized.

## Details

The output directory given with "-o" can use DICOM attributes, by naming those attributes within curly braces. For example, consider "{PatientID}/{StudyDescription}/{SeriesDescription}-{SeriesNumber}" or something similar to produce a hierarchical directory structure. The attributes used in the path should be from the following list:

    PatientID, PatientName, PatientBirthDate, PatientSex
    StudyID, StudyDescription, StudyDate, StudyTime, StudyInstanceUID
    SeriesNumber, SeriesDescription, SeriesInstanceUID
    Modality, AccessionNumber

The files to be copied are specified with search keys, which take the form "-k key=value" where keys can either use the standard names given in the DICOM dictionary, e.g. Modality or SeriesDescription, or can be in the form GGGG,EEEE with hexadecimal group and element values. The tags can also be listed in a query file with the "-q" option (one tag per line). Private tags should be preceded by the private dictionary name in square brackets.
The values used for "-k key=value" can use the wildcards \* and ?, and can also use date ranges of the form "19990103-19990105".
The "-u" option can be used to provide a list of UIDs. Provide a file where the first line of the file is the key (e.g. SeriesInstanceUID) and the rest of the file is the UIDs to match, one UID per line.

## See also

* [[dicomfind]] to find files and pass them to another program
* [[dicomtocsv]] to summarize the DICOM files in a spreadsheet