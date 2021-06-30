We gonna here learn how to use OpenMVG camera and geometry functions that allow computing `bearing vectors` and `reprojection` of 3d points.

Let suppose we have:
- A camera model defined by its `cameras::IntrinsicBase cam;`
- A camera pose defined by `Pose3 pose;` (Store the World to camera transformation)
- A 2d point `Vec2 x;`
- A 3d point `Vec3 X;`

## Bearing vectors (2D -> 3D)
We are computing here the ray passing through the camera center to the 2point image coordinates

```
Vec3 ray = cam(x);

// Works for bunch of 2d points too stored as column
Mat2X points_2d(...);
Mat3X bearings = cam(points_2d);
```

## Projection (3D -> 2D)
We are computing here where a 3D point is projecting on the image plane

```
Vec2 re_projection = cam(pose(X));
```

## Residual errors (2D-2D)
We are computing here the 2d distance between an observation (x) of a 3d point X.

```
Vec2 residual = cam.residual(pose(X), x);
double residual_distance = residual.squaredNorm();

// If you want manage all the residual computation yourself you can use:
Vec2 proj = cam.project(pose(X));
double residual = (x - proj).squaredNorm();
```

# Reprojection errors of a `sfm_data` scene

As we saw before the `sfm_data` container is an efficient container to link Intrinsic and Extrinsic data to Views and Landmarks (3D points and their observations in the views). Here a short code snippet that allows you to compute all the re-projection errors linked to your `sfm_data` scene.

```
 for ( const auto & iterTracks : sfm_data.GetLandmarks() )
  {
    const Observations & obs = iterTracks.second.obs;
    track_length_occurences[obs.size()] += 1;
    for ( const auto & itObs : obs )
    {
      // Getting back the VIEW, the POSE and the CAMERA data link to this observation
      //
      const View * view = sfm_data.GetViews().at(itObs.first).get();
      const geometry::Pose3 pose = sfm_data.GetPoseOrDie(view);
      const cameras::IntrinsicBase * intrinsic = sfm_data.GetIntrinsics().at(view->id_intrinsic).get();

      // Compute the re-projection error
      //
      const double residual = intrinsic->residual(pose(iterTracks.second.X), itObs.second.x).squaredNorm();
    }
  }
```
See [here](https://github.com/openMVG/openMVG/blob/develop/src/openMVG/sfm/sfm_report.cpp#L26) for more details.