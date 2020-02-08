OpenMVG is articulated around three data structures called `SfM_Data`, `Regions` and `PairWiseMatches`. 

The `SfM_data` data structure is a generic container used to store relationships between:
- `Views` image filename and reference to camera intrinsic and pose
- `Intrinsics` camera internal parameters
- `Poses` camera extrinsic parameters
- `Landmarks` 3D Structure (3D points and their visibility information)

The `Regions` data structure is a generic container used to store image descriptions:
- Features (point-based)
- Descriptors (could be a vector of scalars or binary values)

The `PairWiseMatches` data structure is used to store index of corresponding features between pair of images.

Notes:
- `SfM_data/Views` are unique, while `Intrinsics`, `Poses` can be shared.
- This `SfM_Data` structure IO can be JSON/XML/BINARY to ease interoperability with your tools or PLY (Output only) for visualization.

OpenMVG pipelines are articulated around two main concepts:
- Abstract Data Providers
  - `Features_provider`
  - `Regions_Provider`
  - `Matches_Provider`
- Abstract Processing Engines
  - `ReconstructionEngine`

This API allows to easily implement new pipeline and use any data format that a user wants to leverage.