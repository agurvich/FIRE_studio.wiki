
--------
 ### `StarStudio`:
  `FIREstudio` class for making mock hubble images with 
        attenuation along the line of sight. 

* [`StarStudio.get_mockHubbleImage`](#starstudioget_mockhubbleimage) 
* [`StarStudio.render`](#starstudiorender) 
* [`Studio.__init__`](#studio__init__) 
* [`Studio.set_ImageParams`](#studioset_imageparams)
--------
 ### `StarStudio.set_ImageParams`:
 Changes the parameters of the image. If `use_defaults=True` then 
            default values of the parameters will be set. Leave `use_defaults=False`
            to adjust only the keywords passed. 

            Input: 

                maxden = None --  controls the saturation of the image,
                    sets the upper limit of the "colorbar," defaults to 
                    the 99 %'ile of the image surface brightness
                dynrange = None  --  controls the saturation of the image,
                    sets the lower limit of the "colorbar" with respect to maxden,
                    defaults to the dynamic range between maxden and the 10th %'ile
                    of the image surface brightness
                color_scheme_nasa = True -- flag for switching between Hubble vs. SDSS images
                loud = True -- flagwhether print statements should show up on console.
            
            Output: 

                None

Example usage:
```python
starStudio.set_ImageParams(
    maxden=0.1,
    dynrange=10,
    figure_label='Hubble')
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
 ### `StarStudio.get_mockHubbleImage`:
 Projects starlight and approximates attenuatation along line of sight
            into SDSS u, g, and r bands. 

            Input:

                use_metadata = True -- flag to search cache for result
                save_meta = True -- flag to cache the result
                assert_cached = False -- flag to require a cache hit
                loud = True -- whether cache hits/misses should be announced
                    to the console.

                lums = None -- manual input for luminosities
                nu_effs = None -- manual input for effective frequency of input luminosity band

                BAND_IDS = None -- index for luminosity band to project.
                    lambda_eff=np.array([
                        ## Bolometric (?)
                                1.e-5,  
                        ## SDSS u       g       r      i      z
                                3551. , 4686. , 6165., 7481., 8931.,
                        ##      U       B       V      R
                                3600. , 4400. , 5556., 6940., 
                        ##      I      J       H       K
                                8700., 12150., 16540., 21790.])

                    BAND_IDS[i] is ignored if nu_effs[i] is not None

            Output:

                gas_out -- total mass along LOS in pixel, in unknown units
                out_u -- total attenuated luminosity along LOS in pixel
                    in u band, in unknown units
                out_g -- total attenuated luminosity along LOS in pixel
                    in g band, in unknown units
                out_r -- total attenuated luminosity along LOS in pixel
                    in r band, in unknown units
--------
 ### `StarStudio.render`:
 Plots a mock hubble image, along with any annotations/scale bars,
            using the stored image parameters.

            Input: 

                ax = None -- axis to plot image to, if None will create a new figure
                quick = False -- flag to use a simple 2d histogram (for comparison or
                    for quick iteration as the user defines the image parameters)

            Output:

                ax -- the axis the image was plotted to
                final_image -- 2x2x3 RGB pixel array

Example usage:
```python
starStudio.render(plt.gca())
```
--------
 ### `StarStudio.predictParameters`:
  Guesses what the "best" values for maxden and dynrange are from
            the distribution of surface brightnesses in the current image. 
            Looks for the left_percentile and right_percentile and returns
            right_percentile and the distance between it and left_percentile
            (in log space). 
            
            Input:

                left_percentile = 0.1 -- lower bound on image surface brightness percentile
                right_percentile = 0.99 --  upper bound on image surface brightness percentile
                ax = None -- optionally plots distribution of surface brightnesses
                    (in some units...) with overlay of percentiles and such.
                quick = False -- flag to use a simple 2d histogram (for comparison or
                    for quick iteration as the user defines the image parameters)
            
            Output:
                
                maxden -- maximum surface brightness of the image
                dynrange -- distance between maximum and minimum surface brightness
                     in log space. 

--------
 ### `StarStudio.plotParameterGrid`:
  Plots a grid of images that steps in maxden and dynrange to help the user decide
            what values to use, based on their aesthetic preference. Step is applied
            multiplicatively. 

            Input:

                dynrange_init = 100 -- initial value in top left corner of grid
                maxden_init = 1e-2 -- initial value in top left corner of grid
                dynrange_step = None -- step between grid thumbnails, defaults to sqrt(10)
                maxden_step = None -- step between grid thumbnails, defaults to sqrt(10)
                nsteps = 4 -- number of steps in (square) thumbnail grid
                loud = False -- flag for set_ImageParams
                **kwargs -- kwargs passed to set_ImageParams
            
            Ouput:
                
                fig - the matplotlib figure drawn to
                axs - the matplotlib axes in the grid

Example usage:
```python
starStudio.plotParameterGrid(
    dynrange_init=1e3,
    maxden_init=1,
    dynrange_step=.1,
    maxden_step=.1,
    nsteps=2,
    use_colorscheme_nasa=False)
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