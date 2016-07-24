The following command-line tools are provided:

* [[dicomdump]] displays all of the attributes of a DICOM file
* [[dicomfind]] searches a directory for DICOM files, similar to UNIX "find"
* [[dicompull]] and copy files that match a query to a new directory
* [[dicomtocsv]] finds DICOM files and prints requested fields into a .csv file
* [[dicomtonifti]] converts DICOM files to NIfTI format
* [[niftitodicom]] converts NIfTI files to DICOM

## Query options

The tools dicomfind, dicompull, dicomtocsv, and dicomdump support the use of queries via the "-k" and "-q" options.  These options support a unified syntax for supplying attributes to be used in a query.  The following two calls to dicomfind are equivalent, given the following contents of "query.txt":

    dicomfind . -k Modality=MR -k ImageType=ORIGINAL
    dicomfind . -q query.txt

    # query.txt
    Modality=MR
    ImageType=ORIGINAL

The "-k" and "-q" options can be mixed on the same command line, because the file supplied with "-q" is interpreted as a series of "-k" arguments.  The octothorpe "#" can be used to add comments to a query file.