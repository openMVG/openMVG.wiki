OpenMVG provides an end-to-end 3D reconstruction from images framework compounded of 3 layers:

- **Libraries** contain the core logic implementation and algorithms implementation that anyone can reuse in his code.
- **Binaries** provide an easy access to important steps necessary to build a pipeline.
- **Pipelines** chains multiple binaries in order to solve structure from motion problem starting from images.