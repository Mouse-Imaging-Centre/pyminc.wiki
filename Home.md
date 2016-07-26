Welcome to the pyminc wiki!

#  Reading MINC files
## Any MINC file
The simplest way to read in a MINC file is using the function volumeFromFile:

    import pyminc.volumes.factory as pyminc
    
    minc_vol = pyminc.volumeFromFile("input.mnc")
    
    # the data is stored in the .data attribute, and by default is read in with double precision:
    minc_vol.data.dtype
    # dtype('float64')
    
    # get some information from the data:
    minc_vol.data.mean()

    # close the volume and free memory:
    minc_vol.closeVolume()

## Segmentation/label MINC file
If you want to deal with MINC files that store labels, you should use the "label" argument while loading the file. This ensures that the values in the file are mapped onto integers (e.g., to prevent the value 5 to be read in as 5.000002). Note: if you don't specify the dtype (numpy representation) of the volume, it will be set to either the volumeType of the MINC volume (how it is stored on disk) or unsigned int if the data on disk is not some unsigned integer format.

    import pyminc.volumes.factory as pyminc
    import numpy as np

    minc_labels = pyminc.volumeFromFile("labels.mnc", labels=True)

    # dtype is based on the file on disk by default. In this case
    # the file on disk is stored as unsigned byte, and so we have:
    minc_labels.dtype
    # 'ubyte'

    # if we want to be able to deal with more integer values, we can
    # specify this explicitly:
    minc_labels_2 = pyminc.volumeFromFile("labels.mnc", labels=True, dtype="ushort")
    minc_labels_2.dtype
    # 'ushort'

    # get some information about the labels:
    np.unique(minc_labels.data)

    # close files
    minc_labels.closeVolume()
    minc_labels_2.closeVolume()
