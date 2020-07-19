
--------
 ### StarStudio:
  FIREstudio class for making mock hubble images with 
        attenuation along the line of sight. 
    
--------
 ### StarStudio.set_ImageParams:
 Changes the parameters of the image. If `use_defaults=True` then 
            default values of the parameters will be set. Leave `use_defaults=False`
            to adjust only the keywords passed. 

            Input: 
                maxden=.01 -  controls the saturation of the image in a non-obvious way
                dynrange=100  -  controls the saturation of the image in a non-obvious way
                color_schem_nasa=True - 
            
            Output: 
                None

Example usage:
```python
starStudio.set_ImageParams(
    maxden=0.1,
    dynrange=10,
    figure_label='Hubble')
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
 ### StarStudio.get_mockHubbleImage:
  
            Input:
                None

            Output:
                gas_out
                out_u
                out_g
                out_r
--------
 ### StarStudio.render:
 
            Input: 

            Output:
                final_image -- 

Example usage:
```python
starStudio.render(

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