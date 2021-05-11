
--------
 ### `GasStudio`:
 `FIREstudio` class for making gas projection images.
        Can be used for stars, but you will either have to pass smoothing lengths
        in or allow FIREstudio to calculate them itself, which  can take a long time. 

Important methods include: 

* [`GasStudio.weightAvgAlongLOS`](#gasstudioweightavgalonglos) 
* [`GasStudio.render`](#gasstudiorender) 
* [`Studio.__init__`](#studio__init__) 
* [`Studio.set_ImageParams`](#studioset_imageparams)
--------
 ### `GasStudio.set_ImageParams`:
 Changes the parameters of the image. If `use_defaults=True` then 
            default values of the parameters will be set. Leave `use_defaults=False`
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
 passes `kwargs` to:
### `Studio.set_ImageParams`:
 Changes the parameters of the image. If `use_defaults=True` then 
            default values of the parameters will be set. Leave `use_defaults=False`
            to adjust only the keywords passed. 

            Input:

                this_setup_id = None -- string that identies this image setup in the cache,
                    use this to differentiate between things that might otherwise
                    be overwritten.
                use_defaults = False -- flag to overwrite any kwargs that *aren't* passed in
                    this call to their default value. 
                loud = True -- 

                frame_half_width = 15 --  half-width of image in x direction
                frame_half_thickness = 15 -- half-thickness of image in z direction
                frame_center = None -- center of frame in data space

                theta = 0,phi = 0,psi = 0 -- euler rotation angles in degrees

                aspect_ratio = 1 -- shape of image, y/x TODO figure out if this is necessary to pass?
                pixels = 1200 -- pixels in x direction, resolution of image
                figure_label = '' -- string to be put in upper right corner
                'figure_label_side' = 'right' --  corner to put label in

                scale_bar = True -- flag to plot length scale bar in lower left corner
                scale_line_length = 5 -- length of the scale bar in kpc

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
 ### `GasStudio.weightAvgAlongLOS`:
 Projects a weighted quantity along the LOS into pixels. Projection is 
            done with a cubic spline kernel that is renormalized to conserve mass. 

I.e. 

`renorm_i = sum_j ( k(r_ij,h_i))`

where j is a sum over the pixels particle i contributes to.

The maps computed in pixel j are then:

`W[j] = sum_i( k(r_ij,h_i)/renorm_i * weight)`
`Q[j] = sum_i( k(r_ij,h_i)/renorm_i * weight * quantity) / W[j]`

            Input:

                weights --
                weight_name -- 
                    special weight_names are `Volumes` and `Ones`, which do not 
                    have to be present in the snapdict to be used as weights.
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
 ### `GasStudio.massWeightAlongLOS`:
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
 ### `GasStudio.volumeWeightAlongLOS`:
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
 ### `GasStudio.render`:
 Plots a projected image using the stored image parameters.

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
                quick = False -- flag to use a simple 2d histogram (for comparison or
                    for quick iteration as the user defines the image parameters)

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
--------
 ### `Studio`:
 `FIREstudio` parent class that regularizes image setup, rotation, 
        caching, etc between `GasStudio` and `StarStudio` classes. 
    
--------
 ### `Studio.__init__`:
 Initializes a cache file to be read from and sets any image parameters
            that have been passed to init. Extra `kwargs` will be passed to `set_ImageParams`.
            Snapshot dictionaries can be passed to avoid `FIREstudio` using `load_SnapshotData`
            to open them from disk. They require a minimum number of keys to function.

`GasStudio` requires: 
```python
    snapdict['Coordinates'] ## coordinates of the particles
```
(and ideally `'SmoothingLengths'`, in the same units as coordinates, but these can be calculated). 

`StarStudio` requires: 
```python
gas_snapdict['Coordinates'] ## coordinates of the particles
gas_snapdict['Metallicity'] ## metallicity (mass fractions) of the particles 
gas_snapdict['Masses'] ## masses of the particles in 1e10 solar masses
gas_snapdict['Temperature'] ## temperature of the gas in K

star_snapdict['Coordinates'] ## coordinates of the particles
star_snapdict['Metallicity'] ## metallicity (mass fractions) of the particles 
star_snapdict['Masses'] ## masses of the particles in 1e10 solar masses
star_snapdict['AgeGyr'] ## age of particles in Gyr
```
(and ideally `'SmoothingLengths'` for both, in the same units as coordinates for both, but these can be calculated). 

            Input:

                datadir -- directory to put intermediate and output files 
                snapnum -- snapshot number (feel free to lie if you aren't using
                    FIRE_studio to open a snapshot, it is needed for cache file name though)
                sim_name -- name of the simulation, i.e. m12i_res7100. prepends the cache_file_name
                    if the sim_name isn't already in the path to disambiguate caches.  
                cache_file_name = None -- the name of the file to save maps to
                    defaults to proj_maps_%03d.hdf5, changes when you use set_DataParams
                    to choose a snapshot.

                gas_snapdict = None -- an open galaxy gas snapshot dictionary, opens from snapdir/snapnum if None
                    (must then also provide snapdir)
                star_snapdict = None -- an open galaxy star snapshot dictionary, opens from snapdir/snapnum if None 
                    (must then also provide snapdir)
                galaxy_kwargs = None -- dictionary that contains kwargs that should be passed to the opened
                    abg_python.galaxy.Galaxy instance that is used to load snapshot data from disk. 
                master_loud = True -- flag for turning off *all* print statements

                **set_ImageParams_kwargs -- keyword arguments that will be passed to
                    set_ImageParams

            Output:

                None
--------
 ### `Studio.load_SnapshotData`:
 Binds simulation output to self.gas_snapdict and self.star_snapdict.

            Input:

                use_saved_subsnapshots = False -- save/load subsnapshots, uncompressed copies of the snapshot
                    oriented on the main disk with particles within the virial radius. This can 
                    take up lots of disk space. 
                del_galaxy = True -- whether the abg_python.galaxy.Galaxy object should be deleted after 
                    being used to get the snapshot dictionaries.

            Output:

                None/abg_python.galaxy.Galaxy object -- if del_galaxy == False then returns the galaxy object, 
                    otherwise returns None. 
--------
 ### `Studio.print_ImageParams`:
  Prints current image setup to console.

            Input:

                None

            Output:

                None
--------
 ### `Studio.computeFrameBoundaries`:
 Uses current image parameters to calculate the minimum and maximum 
            x, y, and z limits. 

            Input: 
                
                None

            Output:

                None

            Attributes set:
                self.Xmin, self.Xmax -- 
                self.Ymin, self.Ymax -- 
                self.Zmin, self.Zmax -- 
                self.npix_x, self.npix_y -- 
                self.Acell -- 
                
        
--------
 ### `Studio.get_HSML`:
 Compute smoothing lengths for particles that don't have them,
            typically collisionless particles (like stars). 

            Input:

                snapdict_name -- name in the form of `'%s_snapdict'%snapdict_name`
                    that will be used to compute smoothing lengths for. 

                use_metadata = True -- flag to search cache for result
                save_meta = True -- flag to cache the result
                assert_cached = False -- flag to require a cache hit
                loud = True -- whether cache hits/misses should be announced
                    to the console.
                
            Output:

                smoothing_lengths -- numpy array of estimated smoothing lengths
