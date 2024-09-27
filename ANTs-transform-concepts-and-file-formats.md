ANTs is based on ITK, so it is worthwhile reading the [SimpleITK Fundamental Concepts](https://simpleitk.readthedocs.io/en/release/fundamentalConcepts.html) page to become familiar with the representation of images and transforms.

The [slicer primer on coordinate systems](https://slicer.readthedocs.io/en/latest/user_guide/coordinate_systems.html) is also very useful. ITK and ANTs use LPS coordinates, as explained there. These are the "physical coordinates" as defined by ITK / ANTs.


## ANTs registration transforms

By default, ANTs registration outputs an affine transform object (0GenericAffine.mat) and displacement fields for the forward and inverse warps (1Warp.nii.gz, 1InverseWarp.nii.gz). 

## Why is there no inverse affine?

Affine transforms are invertible, so the decision was made long ago to only store the forward affine transform. It is inverted on the fly when needed.

Displacement fields are not invertible, you cannot recover the inverse warp from the forward warp. The inverse can be approximated, but this is not straightforward, so both warps are saved.


## Definition of forward and inverse transforms

The forward transforms are used to move a **point** in physical space within the fixed image to the corresponding point in the moving image.

When resampling the moving image into the fixed space, we start with the grid of points we want to output (the center of every voxel in the fixed space), then warp this point into the moving space to find our sample value.

The inverse transforms move points from moving to fixed space. 


## Displacement field images

The forward displacement field is defined by the domain of the fixed image. It has the same voxel grid, spacing, and orientation as the fixed image, but each voxel is a displacement vector in physical space for a point at the center of the voxel in fixed space, towards the moving space, before applying the affine transform.

The inverse displacement field is **also in the domain of the fixed image**. It has the same voxel grid, spacing, and orientation as the forward warps - but the displacement vectors in each voxel transform points towards the fixed space, **after** applying the inverse affine.

## Example

```python
import shutil
import ants

fi = ants.image_read(ants.get_ants_data('r16'))
mi = ants.image_read(ants.get_ants_data('r64'))

fi = ants.resample_image(fi, (60,60), 1, 0)
mi = ants.resample_image(mi, (60,60), 1, 0)

mytx = ants.registration(fixed=fi, moving=mi, type_of_transform = 'SyN' )

shutil.copyfile(mytx['fwdtransforms'][1], 'movingToFixed0GenericAffine.mat')
shutil.copyfile(mytx['fwdtransforms'][0], 'movingToFixed1Warp.nii.gz')
```

## Applying the transforms

```python
mi_deformed = ants.apply_transforms(fixed=fi,
                                    moving=mi,
                                    transformlist=mytx['fwdtransforms'],
                                    whichtoinvert=[False, False])
```
