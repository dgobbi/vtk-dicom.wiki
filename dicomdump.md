Dump the metadata from a DICOM series as text. 

## Usage

    dicomdump file1.dcm [file2.dcm ...]

## Options

    -k tag          Provide a key to be printed.
    -q <query.txt>  Provide a file that lists which elements to print.
    --help          Print a brief help message.
    --version       Print the software version.

## Description

Given a set of input files, dicomdump will divide them into series,
and dump the metadata for each series.

## Details

The following fields are printed for each attribute:

* the tag, as (GGGG,EEEE) where GGGG and EEEE are in hexadecimal
* the type, as a VR code
* the name of the attribute, according to the DICOM dictionary
* the value of the attribute (see below for more information)
* the length of the value, in bytes

For example,

    (0008,0070) LO "Manufacturer" : [Acme Products] (14 bytes)

The "name" field is always printed without spaces.  This format of the name is sometimes called the "key", and is given in Part 6 of the DICOM standard.

The "value" is printed in square brackets. To support international files, text values are converted to utf-8 before they are printed. Typical example are as follows:

    [Saskatoon]               typical text value
    [ORIGINAL\PRIMARY]        multiple values, separated by backslash
    [This value is long ...]  long value
    [...]                     unprintable value, such as OB, OW, etc.

For UI values, if the UID is part of the DICOM standard (Part 6), then the meaning is provided in curly braces:

    [1.2.840.10008.5.1.4.1.1.12.1] {X-Ray Angiographic Image Storage}

For sequences, the contents of the sequence are indented and printed immediately below.  The DICOM standard allows sequences to be "fixed length" or "delimited".  The text "(1 item)" in the following sample indicates that the sequence is fixed length, while "(delimited)" would indicate that the sequence is delimited.  Special delimiter data elements such as (FFFE,E0DD) are never printed.  For each item, the text "at offset 2750" indicates where the item appears in the file.

    (0040,0275) SQ "RequestAttributesSequence" : (1 item)
      ---- SQ Item 0001 at offset 2750 ----
      (0040,0007) LO "ScheduledProcedureStepDescription" : [MR BRAIN-HEAD] (14 bytes)
      (0040,0009) SH "ScheduledProcedureStepID" : [MR-14-0003451] (14 bytes)
      (0040,1001) SH "RequestedProcedureID" : [MR-14-0003451] (14 bytes)

When given multiple input files, dicomdump will collate the attributes series-by-series.  If the attribute values are the same for all files within a series, the attribute is printed just once.  If the value varies from file to file, then the value will be printed for each file:

    (0020,0032) DS "ImagePositionPatient" : (multiple values)
      0001 [-133.23172333482\-163.04536053893\-80.336194515228] (50 bytes)
      0002 [-133.23172333482\-163.04536053893\-79.336194515228] (50 bytes)
      0003 [-133.23172333482\-163.04536053893\-78.336194515228] (50 bytes)
      0004 [-133.23172333482\-163.04536053893\-77.336194515228] (50 bytes)

The files are sorted by instance number, so the numbering sequence "0001, 0002, etc" will match the instance number unless the series is missing instances or has duplicated InstanceNumbers.

It is important to note that "PixelData" will always be the final attribute that is printed, even if other attributes exist in the file.  This is because the DICOM parser used by dicomdump is designed to quickly skim the file, so it terminates when the PixelData element is encountered (unless encountered within a sequence).

If only a few attributes are to be dumped, then their tags can be given with "-k" (the "-k" option can be repeated as many times as needed).  Tags can given in hexadecimal GGGG,EEEE format, or in text format as specified in the DICOM dictionary.  Alternately, the tags can be listed in a query file given with the "-q" option (one tag per line). Attributes nested within sequences can be specified by giving a tag path e.g. "-k Tag1/Tag2/Tag3".  Either a forward slash or a backslash can be used to separate the components of the path.

    dicomdump -k SeriesInstanceUID -k Modality
    
    ==== /Volumes/Work/Data/Anonymized/IM-0001-46448928-0001.dcm ====
    (0020,000E) UI "SeriesInstanceUID" : [1.3.12.2.1107.5.2.30.25490.2014011612063575738142168.0.0.0] (58 bytes)
    (0008,0060) CS "Modality" : [MR] (2 bytes)

For more information on the -k and -q options, see [[Command Line Tools]].

## Sample output

    ==== /Volumes/Data/barre/XA-MONO2-8-12x-catheter ====
    (0002,0000) UL "FileMetaInformationGroupLength" : [136] (4 bytes)
    (0002,0001) OB "FileMetaInformationVersion" : [...] (2 bytes)
    (0002,0002) UI "MediaStorageSOPClassUID" : [1.2.840.10008.5.1.4.1.1.12.1] {X-Ray Angiographic Image Storage} (28 bytes)
    (0002,0003) UI "MediaStorageSOPInstanceUID" : [999.999.1.19941016.083000.5.104] (32 bytes)
    (0002,0010) UI "TransferSyntaxUID" : [1.2.840.10008.1.2.4.70] {JPEG Lossless, Non-Hierarchical, First-Order Prediction (Process 14 [Selection Value 1])} (22 bytes)
    (0002,0012) UI "ImplementationClassUID" : [999.999] (8 bytes)
    (0008,0000) UL "GroupLength" : [352] (4 bytes)
    (0008,0008) CS "ImageType" : [ORIGINAL\PRIMARY\SINGLE PLANE] (30 bytes)
    (0008,0016) UI "SOPClassUID" : [1.2.840.10008.5.1.4.1.1.12.1] {X-Ray Angiographic Image Storage} (28 bytes)
    (0008,0018) UI "SOPInstanceUID" : [999.999.1.19941016.083000.5.104] (32 bytes)
    (0008,0020) DA "StudyDate" : [19941016] (10 bytes)
    (0008,0023) DA "ContentDate" : [19941016] (10 bytes)
    (0008,0030) TM "StudyTime" : [083000] (8 bytes)
    (0008,0060) CS "Modality" : [XA] (2 bytes)
    (0008,0070) LO "Manufacturer" : [Acme Products] (14 bytes)
    (0008,0080) LO "InstitutionName" : [Community Hospital] (18 bytes)
    (0008,0081) ST "InstitutionAddress" : [Anytown, USA] (12 bytes)
    (0008,0090) PN "ReferringPhysicianName" : [Anonymized] (10 bytes)
    (0008,1030) LO "StudyDescription" : [Cardiac Catheterization] (24 bytes)
    (0008,103E) LO "SeriesDescription" : [Directional Coronary Atherectomy] (32 bytes)
    (0008,1050) PN "PerformingPhysicianName" : [Anonymized] (10 bytes)
    (0010,0000) UL "GroupLength" : [18] (4 bytes)
    (0010,0010) PN "PatientName" : [Anonymized] (10 bytes)
    (0018,0000) UL "GroupLength" : [56] (4 bytes)
    (0018,1063) DS "FrameTime" : [33] (2 bytes)
    (0018,1155) CS "RadiationSetting" : [GR] (2 bytes)
    (0018,1500) CS "PositionerMotion" : [STATIC] (6 bytes)
    (0018,1510) DS "PositionerPrimaryAngle" : [77] (2 bytes)
    (0018,1511) DS "PositionerSecondaryAngle" : [-45] (4 bytes)
    (0020,0000) UL "GroupLength" : [92] (4 bytes)
    (0020,000D) UI "StudyInstanceUID" : [999.999.1.19941016.083000] (26 bytes)
    (0020,000E) UI "SeriesInstanceUID" : [999.999.1.19941016.083000.5] (28 bytes)
    (0020,0011) IS "SeriesNumber" : [5] (2 bytes)
    (0020,0013) IS "InstanceNumber" : [104] (4 bytes)
    (0028,0000) UL "GroupLength" : [124] (4 bytes)
    (0028,0002) US "SamplesPerPixel" : [1] (2 bytes)
    (0028,0004) CS "PhotometricInterpretation" : [MONOCHROME2] (12 bytes)
    (0028,0008) IS "NumberOfFrames" : [12] (2 bytes)
    (0028,0009) AT "FrameIncrementPointer" : [(0018,1063)] (4 bytes)
    (0028,0010) US "Rows" : [512] (2 bytes)
    (0028,0011) US "Columns" : [512] (2 bytes)
    (0028,0100) US "BitsAllocated" : [8] (2 bytes)
    (0028,0101) US "BitsStored" : [8] (2 bytes)
    (0028,0102) US "HighBit" : [7] (2 bytes)
    (0028,0103) US "PixelRepresentation" : [0] (2 bytes)
    (0028,1040) CS "PixelIntensityRelationship" : [LIN] (4 bytes)
    (7FE0,0000) UL "GroupLength" : [920084] (4 bytes)
    (7FE0,0010) OB "PixelData" : [...] (compressed)

## See also

* [[dicomtocsv]] if you want the output formatted for use in a spreadsheet
