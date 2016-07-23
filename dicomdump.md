Dump the metadata from a DICOM series as text. 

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

If only a few attributes are to be dumped, then their tags can be given with "-k"
(the "-k" option can be repeated as many times as needed).  Tags can
given in hexadecimal GGGG,EEEE format, or in text format as specified
in the DICOM dictionary.  Alternately, the tags can be listed in a
query file given with the "-q" option (one tag per line).
Attributes nested within sequences can be specified by giving a tag
path e.g. "-k Tag1/Tag2/Tag3".  Either a forward slash or a backslash
can be used to separate the components of the path.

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
    (0008,0020) DA "StudyDate" : [1994.10.16] (10 bytes)
    (0008,0023) DA "ContentDate" : [1994.10.16] (10 bytes)
    (0008,0030) TM "StudyTime" : [08:30:00] (8 bytes)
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
