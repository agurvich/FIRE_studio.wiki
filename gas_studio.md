
--------
 ### GasStudio:
 `FIREstudio` class for making gas projection images.
        Can be used for stars, but you will either have to pass smoothing lengths
        in or allow FIREstudio to calculate them itself, which  can take a long time. 
    
--------
 ### GasStudio.set_ImageParams:
 Changes the parameters of the image. If use_defaults=True then 
            default values of the parameters will be set. Leave use_defaults=False
            to adjust only the keywords passed. 

            Input: 
                use_defaults = False -- 
                loud = True -- 

                use_colorbar = False -- 
                cbar_label = '' -- 
                cbar_logspace = False -- 

            Output:
                None

Example usage:
```python 
gasStudio.set_ImageParams(
    use_colorbar=True,
    cbar_label='Temperature',
    cbar_logspace=True,
    figure_label='t = 13.8 Gyr')
```
--------
 ### Studio.set_ImageParams:
 Changes the parameters of the image. If `use_defaults=True` then 
            default values of the parameters will be set. Leave `use_defaults=False`
            to adjust only the keywords passed. 

            Input:
                this_setup_id = None -- string that identies this image setup in the cache,
                    use this to differentiate between things that might otherwise
                    be overwritten.
                use_defaults = False -- flag to overwrite any kwargs that *aren't* passed in
                    this call to their default value. 
                edgeon = False -- currently not implemented

                frame_half_width = 15 --  half-width of image in x direction
                frame_depth = 15 -- z-depth of image (thickness is 2*frame_depth)
                frame_center = None -- center of frame in data space

                theta = 0,phi = 0,psi = 0 -- euler rotation angles in degrees

                aspect_ratio = 1 -- shape of image, y/x TODO figure out if this is necessary to pass?
                pixels = 1200 -- pixels in x direction, resolution of image
                figure_label = '' -- string to be put in upper right corner
                scale_bar = True -- flag to plot length scale bar in lower left corner
                noaxis = True -- turns off axis ticks
                savefig = None -- save the image as a png if passed a string
                fontsize = 12 
                
                snapdir - path to simulation output
                snapnum -  which snapshot to open
                sim_name - name of simulation (i.e. m12i_res7100)

            Output:
                None

Example usage:
```python
studio.set_ImageParams(
    this_setup_id='my_custom_setup',
    theta=90,
    scale_bar=False,
    figure_label='high redshift')
```
--------
 ### GasStudio.weightAvgAlongLOS:
  
            Input:
                weights --
                weight_name --
                quantities --
                quantity_name --
                use_metadata=True --
                save_meta=True --
                assert_cached=False --
                loud=True --
                
                snapdict_name -- 'gas' or 'star', where to load arrays that hasn't 
                    been passed from

            Output:
                weightMap -- 
                weightWeightedQuantityMap --
--------
 ### GasStudio.massWeightAlongLOS:
  Wrapper function for easier API if quantity = None 
            but quantity_name is in the snapdict then it will be read for you.

            Input:
                quantity -- 
                quantity_name -- 

                use_metadata=True -- 
                save_meta=True -- 
                assert_cached=False -- 
                loud=True -- 
                snapdict_name='gas' -- 
            
            Output:
                massMap -- 
--------
 ### GasStudio.volumeWeightAlongLOS:
 Wrapper function for easier API if quantity = None 
            but quantity_name is in the snapdict then it will be read for you.

            Volume is calculated as 4/3 pi hsml^3 / 32.
            If you'd like a different volume weight then set self.gas_snapdict['Volume'] = volumes.

            Alternatively, call weightAvgAlongLOS directly with quantity and weights passed.

            Input:
                quantity --
                quantity_name --

                use_metadata=True --
                save_meta=True --
                assert_cached=False --
                loud=True --

                snapdict_name='gas' --

            Output: 
                volumeMap -- a map of the deposited cell volume along the LOS
                    in each pixel.
                volumeWeightedQuantityMap -- the volume weighted quantity along the
                    LOS in each pixel.
--------
 ### GasStudio.render:
 
            Input: 

            Output:
                final_image -- 
Example usage:
```python
gasStudio.render(
    )

```
--------
 ## inherited from: 
 ------- 
 ### Studio:
  
    Input:
        snapdir - location that the snapshots live in
        snapnum - snapshot number
        cache_file_name - name of hdf5 cache file
    
--------
 ### Studio.load_SnapshotData:
 Binds simulation output to self.gas_snapdict and self.star_snapdict.

            Input:
                None
            Output:
                None
--------
 ### Studio.print_ImageParams:
  Prints current image setup to console.

            Input:
                None

            Output:
                None