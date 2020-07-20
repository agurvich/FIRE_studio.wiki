
--------
 ### GasStudio:
 `FIREstudio` class for making gas projection images.
        Can be used for stars, but you will either have to pass smoothing lengths
        in or allow FIREstudio to calculate them itself, which  can take a long time. 
    
--------
 ## inherits: 
 ------- 
 ### Studio:
 `FIREstudio` helper class that regularizes image setup, rotation, 
        caching, etc between GasStudio and StarStudio classes. 
    
--------
 ### Studio.__init__:
 Initializes a cache file to be read from and sets any image parameters
            that have been passed to init.

            Input:

                datadir - directory to put intermediate and output files 
                snapnum - snapshot number (feel free to lie if you aren't using
                    FIRE_studio to open a snapshot, it is needed for cache file name though)
                cache_file_name=None, ##  the name of the file to save maps to
                    defaults to proj_maps_%03d.hdf5, changes when you use set_DataParams
                    to choose a snapshot.
                gas_snapdict=None - an open galaxy gas snapshot dictionary 
                star_snapdict=None - an open galaxy star snapshot dictionary 

            Output:

                None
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
 inherits:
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
                loud = True -- 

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

                massMap -- a map of the deposited cell mass along the LOS
                    in each pixel.
                massWeightedQuantityMap -- the mass weighted quantity along the
                    LOS in each pixel.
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

                ax = None -- axis to plot image to, if None will create a new figure

                weight_name = 'Masses' --
                quantity_name = 'Temperature' --
                weights = None -- 
                quantities = None --
                min_weight = None,max_weight = None --
                min_quantity = None,max_quantity = None --
                weight_adjustment_function = None --
                quantity_adjustment_function = None --
                use_colorbar = False --
                cmap = 'viridis' -- what colormap to use

            Output:

                ax -- the axis the image was plotted to
                final_image -- 2x2x3 RGB pixel array

Example usage:
```python
## makes a gas surface density map
gasStudio.render(
    weight_name='Masses',
    min_weight=-0.1,
    max_weight=1.5,
    weight_adjustment_function= lambda x: np.log10(x/gasStudio.Acell)+10-6 ## log10(msun/pc^2)
    )

## makes a mass weighted temperature map
gasStudio.render(
    weight_name='Masses',
    quantity_name='Temperature',
    min_quantity=2,
    max_quantity=7,
    quantity_adjustment_function= np.log10
    )

## makes a saturation-hue gas surface density + Temperature map
gasStudio.render(
    weight_name='Masses',
    min_weight=-0.1,
    max_weight=1.5,
    weight_adjustment_function= lambda x: np.log10(x/gasStudio.Acell)+10-6 ## log10(msun/pc^2)
    quantity_name='Temperature',
    min_quantity=2,
    max_quantity=7,
    quantity_adjustment_function= np.log10
    ) 
```