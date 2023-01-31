Welcome to the exaSPIM wiki! This wiki serves as documentation on how the exaSPIM works. And how it can be built, aligned, and operated.

## What is the exaSPIM?

The exaSPIM (expansion-assisted selective-plane illumination microscope) project aims to enable open-source dissemmination of a new imaging platform for large-scale imaging of cleared or expanded tissues. By leveraging technologies from the electronics metrology industry, the exaSPIM provides a unique combination of specifications not possible with other imaging systems. These include:

- Compatibility with all major clearing and expansion techniques (RI = 1.33 - 1.56)
- Large field of view (11 x 8 mm) which minimizes the need for tiling across large volumes
- Uniform and near-isotropic 1 x 1 x 1.5 μm resolution
- Capable of imaging large tissue volumes (up to 100 x 55 x 40 mm)
- Fast imaging speeds of ~1 teravoxel/second

Inspired by the [openSPIM](http://www.openspim.org/) and [mesoSPIM](https://www.mesospim.org/) projects, the documentation for building and extending your own exaSPIM is available here.

## Who is the exaSPIM for?

The exaSPIM is for you if you need a flexible microscope that is capable of providing very fast imaging over large volumes. The open-source nature of this project is best suited for those with an experienced research group or team with experienced building custom microscopy systems. 

## What are ideal imaging applications for the exaSPIM?

In theory, the exaSPIM excels at any large-scale imaging application. Two example scientific use cases include:

- Reconstruction of single neurons: the exaSPIM is capable of imaging entire intact mouse brains which have been expanded 3-4X in a single day, yielding an unprecedented effective resolution of 250 x 250 x 375 nm across the entire mouse brain.

- High-throughput screening of cleared tissues: the field of view of the exaSPIM is large enough to image an entire cleared mouse brain coronally at a resolution of 1 x 1 x 1.5 μm with no tiling. This can be performed at a speed of ~30 - 40 minutes per color channel.

## What is the exaSPIM not well suited for?

- The native resolution of the exaSPIM 1 x 1 x 1.5 μm. Therefore it is not well suited for those requiring higher-resolution imaging. Alternative systems using higher numerical aperture optics are better suited for this application.

- The total cost of the exaSPIM is >100,000 USD, and is not a good fit for those looking to construct a microscope with a smaller budget.
